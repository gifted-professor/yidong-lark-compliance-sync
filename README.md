# Yidong Violation Cases to Lark Base

把易董/价值在线「违规案例 - 案例查询」中的案例列表和详情字段，采集后写入飞书多维表格（Lark/Feishu Base）。

这个仓库记录的是一套可复用流程：OpenCLI 控制已登录的 Chrome 读取易董页面，Lark CLI 以用户身份写入飞书 Base。仓库不保存任何 App Secret、登录 token、飞书 Base token、易董 `access_token` 或 `tenant_info`。

## 流程概览

```mermaid
flowchart LR
  A["用户在 Chrome 登录易董"] --> B["OpenCLI 打开违规案例页面"]
  B --> C["进入 violationCommon iframe"]
  C --> D["读取 Vue 行数据"]
  D --> E["字段清洗与笔记生成"]
  E --> F["Lark CLI dry-run"]
  F --> G["写入飞书 Base"]
  G --> H["回填扩展字段 / 点验"]
```

## 字段映射

| 飞书字段 | 来源 | 处理规则 |
| --- | --- | --- |
| 序号 | 当前批次顺序 | 从 1 开始递增 |
| 公司代码 | `row.companyCode` / `row.companyCodeLst` | 为空时写 `无` |
| 公司简称 | `row.companyName` / `row.violateApplyModuleCompanyList` | 去掉 `--` 和空值 |
| 案例标题 | `row.title` | 必填 |
| 案例内容 | `row.content` | 清理 `¶`、多余空行，保留段落 |
| 笔记 | 规则生成或人工补充 | 一句话合规关注点 |
| 公告日期 | `row.eventTimeStr` / `row.releaseTimeStr` / `publishTimeStr` | 文本格式 `YYYY-MM-DD` |
| 处罚日期 | `row.updateTimeStr` / `row.updateTime` | 文本格式 `YYYY-MM-DD` |
| 处理人 | `row.punishOrg` / `row.punishOrganization` | 一般是监管机构 |
| 处罚对象 | `row.violatePersonTxt` / `row.violatePerson` | 逗号分隔 |
| 违规类型 | `innerHits.violation_multi_field_info[].violation_type_label` | 去重后逗号分隔 |
| 处罚类型 | `row.punishTypeLabelAll` / innerHits | 去重后逗号分隔 |
| 案例链接 | Vue router 生成的详情 URL | 保存运行时实际 URL |
| 抓取时间 | 本地生成 | ISO 时间字符串 |
| 状态 | 固定值 | `已导入` |

## 前置条件

- Node.js 和 npm/npx
- Google Chrome，且能登录易董平台
- `git` 和 GitHub CLI `gh`
- 飞书开放平台应用的 `App ID` 和 `App Secret`
- 飞书 Base URL，形如：

```text
https://<tenant>.feishu.cn/base/<base_token>?table=<table_id>&view=<view_id>
```

## 安装 OpenCLI

OpenCLI 用来控制已登录 Chrome。先安装/检查浏览器桥接：

```bash
npx -y @jackwener/opencli doctor
```

如果 `doctor` 提示 Chrome extension 未连接，按提示安装并启用 OpenCLI 浏览器扩展。确认成功后应看到类似：

```text
[OK] Daemon: running
[OK] Extension: connected
Everything looks good!
```

常用命令：

```bash
# 打开页面
npx -y @jackwener/opencli browser yidong open "$YIDONG_ENTRY_URL"

# 绑定当前 Chrome 标签页到 yidong 会话
npx -y @jackwener/opencli browser yidong bind

# 查看标签页状态
npx -y @jackwener/opencli browser yidong state --tab <page-id>

# 在页面上下文执行 JS
npx -y @jackwener/opencli browser yidong eval --tab <page-id> '<js>'
```

## 安装 Lark CLI

```bash
npx @larksuite/cli@latest install
lark-cli --version
```

初始化应用配置。不要把 App Secret 写进命令参数；用 stdin 传入：

```bash
read -s LARK_APP_SECRET
printf '%s\n' "$LARK_APP_SECRET" | lark-cli config init \
  --app-id "$LARK_APP_ID" \
  --app-secret-stdin \
  --brand feishu \
  --lang zh
```

检查配置：

```bash
lark-cli doctor
lark-cli config show
```

## 让用户完成飞书登录

写入用户有权限访问的 Base 时，推荐使用用户身份授权，而不是机器人身份。机器人身份常见错误是 `91403: you don't have permission`。

1. 生成登录链接和 device code：

```bash
lark-cli auth login --domain base --no-wait --json
```

输出里会有：

- `verification_url`
- `device_code`
- `expires_in`

2. 把 `verification_url` 发给用户，或生成二维码：

```bash
lark-cli auth qrcode "<verification_url>" --output base-auth.png
```

3. 用户在浏览器中完成授权后，继续轮询并保存 token：

```bash
lark-cli auth login --device-code "<device_code>"
```

4. 验证用户身份：

```bash
lark-cli auth status --verify
lark-cli doctor
```

`doctor` 中应显示 `user_identity: pass`。

## 解析飞书 Base

先从 URL 解析出 Base 坐标：

```bash
lark-cli base +url-resolve \
  --url "$FEISHU_BASE_URL" \
  --as user \
  --format json
```

然后读取字段，确认字段名和类型：

```bash
lark-cli base +field-list \
  --base-token "$BASE_TOKEN" \
  --table-id "$TABLE_ID" \
  --as user \
  --format json
```

写入前必须 dry-run：

```bash
lark-cli base +record-batch-create \
  --base-token "$BASE_TOKEN" \
  --table-id "$TABLE_ID" \
  --as user \
  --dry-run \
  --json @payload.json
```

真实写入：

```bash
lark-cli base +record-batch-create \
  --base-token "$BASE_TOKEN" \
  --table-id "$TABLE_ID" \
  --as user \
  --json @payload.json \
  --format json
```

逐条回填不同值时，用 `+record-upsert`，不要用 `+record-batch-update`。`+record-batch-update` 会把同一份 patch 应用到所有记录。

```bash
lark-cli base +record-upsert \
  --base-token "$BASE_TOKEN" \
  --table-id "$TABLE_ID" \
  --record-id "$RECORD_ID" \
  --as user \
  --json @patch.json
```

## 易董页面入口

用户先在 Chrome 手动登录易董。登录后进入：

```text
https://<tenant>.easy-board.com.cn/index?inter=/comManager/violationInfoInit&name=违规案例&child=案例查询
```

页面是 SPA，外层 URL 可能不会明显变化。案例列表通常在 iframe：

```js
document.querySelector("#violateSearchFrameAll")?.src
```

推荐把当前标签页切到 iframe 的真实地址，后续读取会更稳定：

```bash
npx -y @jackwener/opencli browser yidong eval --tab <page-id> \
  '(() => { const src = document.querySelector("#violateSearchFrameAll")?.src; if (src) location.href = src; return src; })()'
```

确认列表加载：

```bash
npx -y @jackwener/opencli browser yidong eval --tab <page-id> \
  '(() => ({url: location.href, rows: document.querySelectorAll("tr.el-table__row").length, text: document.body.innerText.slice(0, 200)}))()'
```

## 抓取 50 条列表数据

列表页的主 Vue 实例中有分页参数，可以把第一页改成 50 条：

```js
(() => {
  const v = document.querySelector(".container").__vue__;
  v.queryParam.pageSize = 50;
  v.queryParam.startRow = 1;
  v.$refs.paper.setPageParam(1, 50);
  v.$refs.paper.search(v.queryParam.orderByName, v.queryParam.orderByOrder);
  return { pageSize: v.queryParam.pageSize, startRow: v.queryParam.startRow };
})()
```

等待页面有 50 行：

```js
new Promise(resolve => {
  let tries = 0;
  const tick = () => {
    const rows = document.querySelectorAll("tr.el-table__row").length;
    if (rows >= 50 || tries++ > 20) resolve({ rows });
    else setTimeout(tick, 500);
  };
  tick();
})
```

读取行数据时，不要依赖标题 `<a>` 的 `href`。列表标题元素本身通常没有 `href`，真实数据在 Vue row 上：

```js
const rows = [...document.querySelectorAll("tr.el-table__row")]
  .slice(0, 50)
  .map(tr => tr.__vue__?.$props?.row || tr.__vue__?.row);
```

详情链接用 `violateId` 和当前路由参数生成。银行/保险/人民银行等来源通常走 `bankViolationDetail`，其他走 `newViolationDetail`：

```js
const isBankStyle = row.violationSourceFlag === "01" || row.violationSourceFlag === "04";
const route = isBankStyle
  ? { name: "bankViolationDetail", path: "violation/bankViolationDetail", query }
  : { name: "newViolationDetail", path: "/newViolation/newViolationDetail", query };
const href = vm.$router.resolve(route).href;
```

## Payload 形状

`lark-cli base +record-batch-create` 接收：

```json
{
  "fields": [
    "序号",
    "公司代码",
    "公司简称",
    "案例标题",
    "案例内容",
    "笔记",
    "公告日期",
    "处罚日期",
    "处理人",
    "处罚对象",
    "违规类型",
    "处罚类型",
    "案例链接",
    "抓取时间",
    "状态"
  ],
  "rows": [
    [
      1,
      "无",
      "示例公司",
      "示例案例标题",
      "一、案情简介\n...",
      "一句话合规关注点",
      "2026-06-30",
      "2026-06-29",
      "监管机构",
      "处罚对象",
      "违规类型",
      "处罚类型",
      "https://...",
      "2026-06-30T12:00:00.000Z",
      "已导入"
    ]
  ]
}
```

注意：

- 单次 `batch_create` 最多 200 行。
- 空公司代码写 `无`，不要留空。
- 笔记可以先用规则生成，后续人工修改。
- 重复运行前建议先按 `案例链接` 或 `案例标题` 检查是否已存在，避免重复创建。

## 笔记生成规则

当前笔记风格是一句话短评，偏“合规关注点”而不是长摘要。例如：

- `资管计划主动管理与风险控制不到位`
- `定期报告逾期披露，相关责任人被采取监管措施`
- `收入确认方法依据不足，财务信息披露不准确`
- `关联方资金占用且未及时履行信息披露义务`
- `私募基金信披、内控及备案管理多项违规`

建议优先级：

1. 先看 `违规类型`
2. 再看 `案例内容` 中的事实关键词
3. 用 `处罚类型` 补充严重程度
4. 保持短句，方便人工复核

## 安全规则

不要提交这些内容：

- 飞书 `App Secret`
- `~/.lark-cli/config.json`
- `device_code`、OAuth token
- 易董 URL 中的 `access_token`、`tenant_info`
- 临时 payload、patch、导出文件
- 含个人手机号、客户经理、真实账号昵称的截图或日志

提交前检查：

```bash
rg -n "appSecret|access_token|tenant_info|device_code|refresh_token|authorization|Bearer|cli_[a-zA-Z0-9]|secret" .
git status --short
```

## 发布到 GitHub

```bash
git init
git add README.md docs .gitignore LICENSE .env.example
git commit -m "docs: document yidong to lark workflow"
gh repo create <repo-name> --public --source=. --remote=origin --push
```

如果已经有远端：

```bash
git remote -v
git push -u origin main
```

## 已知限制

- 该流程依赖用户已有易董登录态。
- 易董的 `access_token` 和 `tenant_info` 是动态参数，必须运行时读取，不要硬编码。
- 飞书 Base 字段类型应先用 `+field-list` 确认；日期字段如果是 text，就按文本写入。
- 非上市主体可能没有证券代码，此时写 `无`。
- 当前笔记是规则生成，不等同于法律意见。
