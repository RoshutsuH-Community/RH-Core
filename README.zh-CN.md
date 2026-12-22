# RH 核心框架

[English](README.md) · [讨论区](https://github.com/RoshutsuH-Community/RH-Core/discussions) · [参与共建](CONTRIBUTING.md) · [文档许可 · CC BY-NC-SA 4.0](LICENSES/CC-BY-NC-SA-4.0.txt) · [代码许可 · RHPL-NC](LICENSE.md)

> **《Roshutsu & H》社区项目，目前处于设计阶段。** 后续代码将在本仓库维护。现阶段先公开设计稿，尚未发布可安装的插件或正式接口。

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

## 代码许可

目前公开的是设计方案。除另有声明外，本仓库今后发布的 RH-Core 原创程序代码、工程文件、构建脚本及相应编译产物采用 **RHPL-NC**（2026 年 12 月 23 日版）。以[中文正式文本](LICENSE.md)为准，另附[英文参考译本](LICENSES/RHPL-NC.en.md)。

禁止商用。分发原版或改版都要沿用同一版许可，并向每位接收者提供完整对应源码。只调用公开接口的独立扩展可依第六条自行选择许可。第七条对模型研发、训练、评测和蒸馏等用途的特别限制只针对 Anthropic 及其关联公司的模型。独立使用者仍可按第七条第五、六款使用 Claude 等工具完成具体任务。

## 文档许可

本仓库的原创说明、设计稿和提案模板采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)（署名、非商业性使用、相同方式共享）。允许为非商业目的转载、翻译和改编。分享时请注明作者与来源，附上许可链接，标明改动并保留原有声明。公开分享改编版须遵守相同方式共享条款。详见[许可全文](LICENSES/CC-BY-NC-SA-4.0.txt)。

署名示例　[RoshutsuH-Community 的 RH-Core 贡献者](https://github.com/RoshutsuH-Community/RH-Core)，CC BY-NC-SA 4.0，已翻译并补充示例。

授权只涉及这些原创文档。游戏本体、Mod 程序、第三方素材和外部链接内容均有各自的权利归属。
