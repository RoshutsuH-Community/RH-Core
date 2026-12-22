# RH 核心框架

[English](README.md) · [参与共建](CONTRIBUTING.md)

> **《Roshutsu & H》社区设计讨论。** 这里目前只有设计稿，尚未发布可安装的插件或正式接口。

**买两瓶水，任务加二，账本记一笔，玩家只付一次钱。** 做售货机、任务和记账的三位作者，各写自己的部分就能完成联动。

[阅读事件约定和完整例子](docs/DESIGN.zh-CN.md) · [提出使用场景](https://github.com/RoshutsuH-Community/RH-Core/issues/new/choose)

## 接入后能省掉哪些工作？

- 一次登记模型、物品、类型、分组、商店、穿戴位置和能力，复用稳定标识、游戏编号映射和旧档迁移。
- 登记自定义事件的条件、逻辑、优先级、动作和动画。其他作者可以主动请求、监听结果或等待指定的一次动作。
- 共用属性修正、冷却、时间、角色占用、动作交接和中断清理。
- 为编辑器公开字段的类型、含义和可选值。任务作者可以直接组合已经登记的条件和动作。

我们想先让一位作者接入商店，另一位作者写任务监听。你的 Mod 需要成交记录里有哪些字段？碰过旧档里认错物品的情况吗？

## 三个项目怎样配合

核心框架和模组管理是两个并列的底层 Mod。作者可以直接接入其中任一个，无需安装手机。手机依赖核心框架，对接模组管理，并向其他 Mod 提供共用的应用界面。

| Project · 项目 | Role · 分工 |
|---|---|
| [RH Core](https://github.com/RoshutsuH-Community/RH-Core) | Gameplay foundation · 玩法底层，开放注册和执行接口 |
| [RH Mod Manager](https://github.com/RoshutsuH-Community/RH-ModManager) | Settings and input foundation · 配置和按键底层，面向各系列 |
| [RH Phone](https://github.com/RoshutsuH-Community/RH-Phone) | App host built on Core with Mod Manager integration · 依赖核心框架，对接模组管理 |

欢迎用中文或英文提出问题、反例和改进建议。[查看参与方法](CONTRIBUTING.md)。
