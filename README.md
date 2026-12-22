# RH Core

[简体中文](README.zh-CN.md) · [Discussions](https://github.com/RoshutsuH-Community/RH-Core/discussions) · [Contribute](CONTRIBUTING.md) · [Docs · CC BY-NC-SA 4.0](LICENSES/CC-BY-NC-SA-4.0.txt)

> **Design phase · Roshutsu & H.** This is the project repository for the future mod. We are publishing the design first. There is no installable plugin or stable API here yet.

**One transaction, many mods.** A new vending machine sells two bottles of water. A quest counts two bottles, a ledger records one payment and the player is charged once. None of the authors needs a list of the other two mods.

[Read the event contract and worked examples](docs/DESIGN.md) · [Propose a use case](https://github.com/RoshutsuH-Community/RH-Core/issues/new/choose)

## What would an author receive?

- **A registry** for models, items, types, groups, shops, wardrobe slots and abilities, with stable IDs and save migration.
- **An event API** for declaring conditions, providing custom logic, issuing requests, observing completed facts and waiting for a specific result.
- **Shared execution rules** for attributes, modifiers, cooldowns, timing, NPC control, action priority and animation cleanup.
- **Field definitions** that an editor can render, so a quest author can combine existing conditions and actions without writing a plugin.

Our first proposal pairs a checkout provider with an independent quest listener. What would your mod need in a receipt? Where have you seen a save lose the identity of an item?

## How the three projects fit together

Core and Mod Manager are peer foundations. Authors can use either without the phone. Phone depends on Core, integrates Mod Manager and provides shared app services to other mods.

| Project · 项目 | Role · 分工 |
|---|---|
| [RH Core](https://github.com/RoshutsuH-Community/RH-Core) | Gameplay foundation · 玩法底层，开放注册和执行接口 |
| [RH Mod Manager](https://github.com/RoshutsuH-Community/RH-ModManager) | Settings and input foundation · 配置和按键底层，面向各系列 |
| [RH Phone](https://github.com/RoshutsuH-Community/RH-Phone) | App host built on Core with Mod Manager integration · 依赖核心框架，对接模组管理 |

Questions, counterexamples and design changes are welcome in English or Chinese. [How to contribute](CONTRIBUTING.md).

## Documentation license

The original project notes, design drafts and proposal template are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). You may share, translate and adapt them for noncommercial purposes. Credit the authors, link the source and license, retain notices and indicate changes. Shared adaptations must follow the ShareAlike terms. See the [full license](LICENSES/CC-BY-NC-SA-4.0.txt).

Example credit — [RH-Core contributors, RoshutsuH-Community](https://github.com/RoshutsuH-Community/RH-Core), CC BY-NC-SA 4.0, translated with additional examples.

This grant covers the original documentation only. The game, mod software, third-party assets and linked material retain their respective rights.
