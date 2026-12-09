# UNIME 工程学习与复盘 / Engineering Learning Journal

把真实 Shopify 项目中的修复变成能理解、能练习、能复述的工程案例。主要使用中文，关键术语附英文。

这里是学习资料库，不是部署用的主题仓库。修复代码在 [Shopify-Project](https://github.com/easonmia/Shopify-Project)。文档只记录有依据的结论，不将本地测试通过写成线上功能已验证。

## 从哪里开始

1. 阅读 [真实工作流程](WORKFLOW.md)，先理解备份、分支、PR 与上线的区别。
2. 阅读 [历次修改索引](lessons/00-change-index.md)，理解之前修复的目的。
3. 阅读 [本次完整案例：defer 与脚本加载顺序](lessons/08-defer-slider-script.md)，完成文末练习。
4. 后续修改使用 [复盘模板](templates/change-review.md)，记录验证结果和仍未确认的内容。

## 验证证据的四层

| 层级 | 能说明什么 | 不能说明什么 |
|---|---|---|
| 自动测试 / Automated tests | 覆盖到的代码行为通过 | 所有浏览器、真实支付都正常 |
| 静态检查 / Static analysis | 发现规则能识别的问题 | 没有误报或运行时问题 |
| 草稿浏览器测试 / Draft QA | 指定主题、设备和路径实测 | 当前公开主题也已更新 |
| 真实业务验收 / Acceptance | 支付、邮件、库存、物流等具体链路验证 | 未测试区域或第三方服务始终正常 |

## 数据边界

不存放访问密码、令牌、客户数据、私人地址、后台截图、Git bundle 或付款资料。仓库初始为 private；后续公开前再次审阅所有历史提交。

## 当前边界

2026-12-10：浏览器验收按项目负责人要求暂停，待修复和草稿同步完成后统一检查。GitHub 推送、PR 合并、Shopify 上传和主题发布是四个独立动作。
