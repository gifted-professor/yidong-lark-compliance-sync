# 易董平台入口地图

起点：`https://<tenant>.easy-board.com.cn/index`

登录后页面标题：`易董平台-价值在线信息科技股份有限公司`

自动化建议：优先通过 OpenCLI 控制已登录 Chrome。当前验证过的基础命令：

```bash
npx -y @jackwener/opencli doctor
npx -y @jackwener/opencli browser yidong open 'https://<tenant>.easy-board.com.cn/index' --window foreground
npx -y @jackwener/opencli browser yidong tab list
npx -y @jackwener/opencli browser yidong state --tab <page-id>
```

## 顶部固定入口

- 首页：logo / `首页`
- 更多产品：`ESG`、`市值管理平台`、`舆情`、`会记`
- 下载：易董统一登录平台、易董 APP
- 消息：右上角消息入口，当前页面显示未读角标
- 系统：公司充值、用户管理、公司管理、系统管理
- 用户菜单：个人中心、会员中心、我的订单、收藏/笔记、浏览记录、修改密码、微信绑定、产品共创、帮助中心、客户关怀、退出
- 快捷菜单：首页下方可见快捷入口：违规案例、法律法规、公告检索、合规问答

## 主导航

### 首页

- 首页：`/home/init`
- 我的任务：`/myTask/myTaskInit`
- 法律法规：`/lawLibrary/init`
- 股东分析：`/shareholderAnalysis`
- 问询函件：`/comManager/letterInfoInit`
- 公告检索：`/announcement/init`
- 用户管理：`/user/peronInfo`
- 公司管理：`/company/companyInfo`

### 合规

- 服务通知：`/supCompany/companySupTrainInit`
- 法律法规：`/lawLibrary/init`
- 合规问答：`/compliance/complianceInit`
- 违规案例：`/comManager/violationInfoInit`
- 问询函件：`/comManager/letterInfoInit`
- 合规动态：`/comManager/query`

### 信披

- 公告检索：`/announcement/init`
- 信披管理：`/declare/noticeHelper`
- 事项管理：`/itemManage/itemManageInit`
- 重组报告书工具：`/recapitalizeReport/init`
- 定期报告工具：`/regularReports/init`

### 治理

- 电子签名：`/signature/signatureInit`
- 董监高履职工具：`/independent-director/init`
- 会议管理：`/meetingManager/initData`
- 云会议：`/tencentMeeting/init`
- 易董合规终端：`/shareholderAnalysisHgzd`
- 股权激励管理：`/equityManage/equityInit`
- 股份增减持管理：`/tradeCompliance/init`
- 我的任务：`/myTask/myTaskInit`
- 交易与关联交易：`/tradeSetting/tradeAndRelationTradeInit`
- 回购方案设计：`/repDesign/repDesignInit`
- 文件管理：`/fileManage/init`
- 函件管理：`/comManager/comLetterUnitInit`
- 规章制度：`/lawLibrary/queryRulesInit`
- 公司章程工具：`/companyPolicy/init`
- 预警监控助手：`/businessOpportunity/init`
- 可转债监控：`/convertibleBondInfo/convertibleBondInfoInit`，页面配置显示为未启用

### 市值

- 投关管理：`/inverstorRelationship/init`
- 股东分析：`/shareholderAnalysis`
- 股东会工具：`/shareholderAnalysisGj`
- 股东会工具使用权：`/authorization/stockholdersMeeting`
- 市值分析：`/marketValueReport/init`
- 机构调研：`/inverstorRelationship/researchGroupInit`
- 互动问答：`/interactqa/init`
- 研究报告：`/researchReport/researchreportinit`
- 舆情：`/nmas/getTokenForNmas`
- 采微：`/ipwArticle/ipwArticleInit`
- 投关网站检索：`/roadshow/irwsearch`

### 数据

- 并购重组：`/mergersCase/mergersCaseInfoInit`
- 再融资：`/priCase/init`
- 股权激励：`/incentive/view`
- 回购：`/repCase/init`
- 商誉：`/goodWill/init`
- 股权质押：`/pledge/init`
- 财务分析：`/financeReport/init`
- 融资统计：`/financeStatistics/financeStatisticsInit`
- 资本运作机构：`/agyPortrain/init`
- 上市公司统计：`/listedCompanyStatistics/init`
- 易董 ESG 评级：`/esgRatings/ratingInit`
- 募投项目（增强版）：`/raisingPro/view`
- 分红送转：`/dividend/view`
- 股权穿透：`/equityPenetration/init`
- 公司画像：`/portrait/view`
- 分拆上市：`/carveout/view`
- 融资融券：`/mtss/mtssInit`
- 虚假陈述：`/misCase/init`
- 董办工作总结：`/director-work-summariz/init`
- 数据浏览器：`/dataBrowserManager/tdbfDataBrowser`
- 董监高画像：`/djgPerson/djgCompanyInit`
- 权益变动：`/equityChangeCase/view`

### 服务

- 路演管理：`/activityManage/activityInit`
- 价值干货：`/valueInformation/valueGoodsInit`
- 易董千星：`/yidongCollege/init`
- 培训活动：`/trainingManage/init`
- 产品操作指南：`/yidongCollege/classRoomInit`
- 咨询服务：`/consultingServices/inforDisclosureCounselingInit`
- e 公司：`/thirdApi/eCompany/eCompanyInit`
- 招聘管理：`/recruitSearch/recruitSearchInit`
- 考试系统：`/examSystem/init`
- 增值服务：`/valueAddedService/valueAddedServiceInit`
- 董高生日关怀：`/djgBirthdayCare/djgBirthdayCareInit`

### AI

- 易董知易：`/ai/aiZhiYiHome`
- AI 助手：`/ai/zhiyiHome`
- AI 纠错：`/ai/aiCorrect`
- 数字人：`/ai/init`
- AI 定制化方案：`/ai/aiMade`

### 导航速览

- 页面存在独立入口，通常用于展开全站导航。
- 自动化上可作为备用路径：当主导航 hover/click 不稳定时，从导航速览或页面隐藏菜单配置读取目标入口。

## 市值管理平台入口

顶部“更多产品”里的 `市值管理平台` 对应一套单独的菜单配置，最多三层可理解为：

- 知识库：法律法规、市值管理知识图谱、市值管理资讯、提质增效方案工具
- 市值管理工具：市值看板、股价全景、指数查询、云会议、产业链、易董会记、智能 H5
- 投资者关系：路演管理、活动记录、投资者档案、AI 投关问答、互动易&e互动回复、公司问答管理、股东数据管理、投关报告、投关网站管理、投资机构、投资产品、买方投资者、机构持股分析
- 分析师关系：分析师、研究报告（增强版）、机构调研（增强版）
- 媒体关系：舆情监测、媒体分析、稿件传播分析、舆情分析报告、稿件传播、稿件助手、舆情 AI 预警
- 公共关系：可视化财报（增强版）、资本市场奖项、路演广场
- 资本运作：薪酬分析报告、增持

## 自动化定位备注

- 入口 URL 多数是相对路径，可拼成 `https://<tenant>.easy-board.com.cn` + path。
- 页面内存在隐藏菜单配置，能读到 `name/url/enabled/code/parent`；这比纯点击菜单更稳定。
- 读信息优先使用 `opencli browser yidong eval` 或 `state`；需要进入具体页面时再 `open` 对应 URL。
- 对会提交、删除、发消息、修改权限、上传文件的页面，只先读取，不自动点击最终提交按钮。
