# Star Rail Video Skydive

让 Codex 对照本地攻略，使用 Skydive 在 Windows 版《崩坏：星穹铁道》中定位并收集二维市宝箱。

**当前阶段为需求与实施规格。** 需求 v1.0 已确认。仓库尚未提供可安装的收集技能，Skydive 移动和真实开箱仍待验证。

## 先看哪份文档

|想了解的内容|入口|
|---|---|
|一次请求如何从选点走到验收|[实施规格 v1.0](docs/specs/star-rail-video-skydive.md)|
|哪些动作可以执行、什么时候必须停|[需求文档 v1.0](docs/requirements/star-rail-video-skydive.md)|
|8 项验收所需的输入、方法和证据|[Agent 执行附册](docs/requirements/agent/star-rail-video-skydive.json)|
|选择这些规则的依据|[决策摘要](docs/interviews/star-rail-video-skydive.md) · [术语表](GLOSSARY.md)|
|已经测过什么、哪些结果不能外推|[可行性测试摘要](docs/research/star-rail-video-skydive.md)|

## 首轮只验证一个新普通箱

1. 用 FrameTrace 从攻略中找出目标、地标和可回查时间。跟随现场地图选路，保留原编号。
2. 确认游戏处于自由探索状态，只用 Skydive 验证地图、短移与转向。输入无法证实时停止。
3. 交互前核对分类计数和准确选项。交互后核验新奖励、交互消失、同图同分类计数增加。无论是否通过，都不再开第二箱。

完整目标是对照攻略 1–27 逐项核验，同时检查游戏显示的分类计数。两者分开记录，攻略序号不代表实机成绩。

仓库只包含公开文档。玩家进度、游戏截图、原始视频和本机取证材料均不随仓库分发。
