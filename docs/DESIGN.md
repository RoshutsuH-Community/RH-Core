# RH Core design proposal

[简体中文](DESIGN.zh-CN.md) · [Overview](../README.md) · [Discuss](https://github.com/RoshutsuH-Community/RH-Core/discussions) · [CC BY-NC-SA 4.0](../LICENSES/CC-BY-NC-SA-4.0.txt)

## Start with a vending machine

One author writes a quest to buy two bottles of water. A second adds a vending machine. A third wants a spending history on the phone. Can all three work without patching each other's mods?

| Author | Supplies | Reuses |
|---|---|---|
| Vending machine | Water ID, price, stock, eligibility and delivery | Catalogue, quotes, validation, payment, delivery and receipts |
| Quest | Start node, buyer, product, target quantity and timeout branch | New receipts after the node starts, counted by quantity |
| Ledger | Save, buyer and reporting period | Actual amount paid, deduplicated by transaction ID. The phone displays the result |

Buying both bottles at once advances the quest by two and adds one ledger entry. Cancelling does neither. The machine works without the quest. Two distinct purchases of identical items still count twice.

## What authors can register

Each definition has a provider, stable local ID, content version, supported protocol version and dependencies. Labels can be translated. Collect definitions before resolving references, then activate each valid entry once. A missing requirement should disable only the affected entry, with a diagnostic identifying the provider, field and reason.

| Definition | Author supplies | Core provides |
|---|---|---|
| Models, item types, items and groups | Assets, attachment points, materials, preview, ownership and usage rules, placement and sorting | Game bindings, reference lookup, numeric IDs and durable mappings |
| Shop and wardrobe | Shelf or reward, dynamic pricing, stock, slots, coverage and exclusions | One catalogue for PC and phone, purchase checks, outfit changes, refresh and reasons for refusal |
| Custom events | Who may request them, timing, participants, parameters, priority, conditions, actions, animation and outcomes | Discovery, requests, waits, subscriptions, cancellation, cleanup and a trace |
| Actions and animation | Executor, actors, body parts, resources, phases, interruption and recovery | Acquisition, handover and release. The provider performs the action |
| Attributes and abilities | Target, timing, attribute, unit, operator, duration, stacking, trigger and cooldown | One calculation with a breakdown by source, plus learned and equipped state |
| Time and persistence | Real or game time, pause scope, save scope and legacy IDs | Preserve other time requests during a pause, retire stale waits and preserve data for missing providers |

The quest editor and code should use the same field definitions. Each field declares its type, units, default, range, dependencies and error cases. Loaded mods can contribute new behavior. Data files compose published conditions and actions.

## A proposed event contract

Names below are examples for review. There is no released API yet.

| Operation | Meaning |
|---|---|
| Query | Read current state. Zero, a failed condition and a missing provider are distinct |
| Subscribe | Observe a completed fact. Multiple listeners may react without repeating the original transaction |
| Wait for the next match | Record a sequence number on entry. Count matching later facts by occurrence or quantity |
| Request and wait | Create the request ID and wait record before dispatching to one handler. An immediate response is safe. Only that request's terminal result counts |

For `shop.purchase.completed`, the shop publishes a receipt. Core attaches an event ID, sequence, provider, save and scene. The shop supplies buyer, transaction ID, product ID, quantity and actual payment. Preview, cancellation, expired quotes and failed deliveries produce no sale. If payment precedes a failed delivery, restore the balance or retain a recoverable pending record. Retries keep the transaction ID and cannot charge twice.

Re-entering a quest node creates a fresh wait. Cancelling a wait and cancelling an action are separate decisions. Actions can complete, be refused, fail, be cancelled or time out. A late result from a previous scene cannot advance a new node. A listener failure cannot undo someone else's successful checkout.

## Why track control of a character?

Imagine a night-time drink offer selects an NPC already guiding the player. Does the guide need movement, a hand or a full-body pose? Inspect the state, then acquire all required resources together. On refusal, choose someone else, wait or stop. If interruption is permitted, let the previous action stop its animation, restore the pose and release its claims first. Late cleanup can only release its own claims.

In one crash report, an NPC reported a thrown-object injury about 11 seconds before a crash during an escort animation. That sequence alone does not establish a cause. A useful local trace would show the actor, provider, request ID, resources, previous owner, animation phase, handover and end reason. Mark unobserved actions as unknown. The player decides what to share.

## Two migration problems

- **Reused numbers.** The converter in Cowgirl Set 1.0.4 and an item in Lubricant Mod 5.2.0 both use `190608`. New definitions should use provider and local IDs with mappings stable across load orders. If a legacy save contains only an ambiguous number, preserve it and report the ambiguity. Load order cannot prove ownership.
- **Changed slots.** After game version 1.0.2, some players reported seeing only one of three bell accessories. A version adapter should map stable slot names to the current wardrobe. If a slot is unavailable, explain why and preserve the purchase for a future adapter.

## What an attribute rule needs to say

Consider a skill that saves stamina while crawling. The target is the player. Apply it just before movement stamina is charged, only while equipped and crawling. Multiply movement cost by 0.8 for that calculation. With a base cost of 10 and a flat gear reduction of 2 applied first, the result is 6.4. Both the order and the numbers are examples. Each modifier should identify its source. Removing the gear removes only its contribution. Different attributes can declare different stacking rules.

Phone level may supply loadout capacity. Each equipped ability takes one slot until removed, including during cooldown or before its first trigger. Consumable effects without an equip action do not take slots.

## Questions for the first milestone

1. What evidence is enough to recover an ambiguous item ID? What choices should the player get if evidence is missing?
2. How should checkout recover when another mod refuses delivery after payment? Can a provider supply a reversible delivery step?
3. Could two authors implement the vending machine and quest sides from this contract alone? Which field is missing?
