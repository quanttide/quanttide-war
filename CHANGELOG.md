# Changelog

## [Unreleased]

- bump `apps/qtgame-war`：拆除常驻教学层（引导浮层、提示条、教学模式开关全下线），只留首回合一条操作提示；玩法与上版一致（两翼判据、分值、解锁时序逐字核对），另加首屏压缩与选中卡可走/可打提示，push main 已上线 war.game.quanttide.com
- bump `apps/qtgame-war`：合入实验室定稿版——四支编制（16、17、18 师与特务团）阶段解锁灰态、两翼判据改读援军位置、炮火急袭一次性齐射，分值重配为进抵 10 / 封口 20 / 西线 15 / 东线 10 / 主峰 35 / 保全 10
- bump `apps/qtgame-war`：推翻 Flutter 引擎与实验原型（删 `src/`、`examples/`、`scripts/`、旧推演脚本），改以孟良崮单文件 HTML 为基底，新增 `deploy-site.yml`（push main → OSS + CDN），上站 war.game.quanttide.com
- 注册五个数据资产子模块：`data/roadmap`、`data/profile`、`data/insight`、`data/brochure`、`data/intention`（→ quanttide-{类型}-of-war-gaming）；内容自 quanttide-founder 对应资产仓的 `qtgame-war/` 分区迁入，README 改为数据/文档/应用三表

- 新增子模块 `apps/qtgame-war` → quanttide/qtgame-war。

- 初始化领域仓库：注册教程（`docs/tutorial` → `quanttide-tutorial-of-war-gaming`）；其余数据资产暂未创建。
