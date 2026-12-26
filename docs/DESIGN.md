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
| [Character state on demand](#who-needs-to-hear-the-bell) | Trigger, actors of interest, fields, deadline and end condition | Reuse game results, share equivalent reads, notify relevant subscribers and explain missing data |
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

## Who needs to hear the bell?

A bell rings once. A quest needs to know whether anyone heard it. A companion mod excludes its own participants. An NPC behavior mod decides who should investigate. All three can share the sound and its confirmed listeners while keeping their own rules. When the bell is silent, this subscription has no reason to scan the school. This is a proposal. Its performance has yet to be measured.

1. **Emit the sound.** The source supplies position and intensity when it emits the sound. Core adds an ID, time and scene to that occurrence. It uses the game's listener notifications. Subscribers never need to replay the sound.
2. **Confirm who heard it.** The hearing provider applies the source's distance, occlusion and exclusion rules. Each confirmation identifies the sound and listener. Count each pair once, even if several methods report it. Two NPCs hearing the same ring count as one audible event and two listeners. A recent sighting or a suspicion score can help narrow the search. If evidence is missing, return “unknown” and keep the quest waiting.
3. **Decide what happens.** The quest can count the result. The behavior mod can request an investigation. Before moving anyone, check that the actor is still present, can move and is available under current quest and companion claims. Only the controller that completes the handover may issue a movement order. Hearing a sound, accepting an assignment and arriving are separate facts.

### When to read again

| Need | When to do the work | What must be preserved |
|---|---|---|
| Movement permission, action restrictions, stamina cost | Check synchronously before the operation. Read only the fields required for this decision | Recheck at execution if a preview could be stale. Preserve each refusal, its source and all other active restrictions |
| Hearing a sound, receiving an item, completing a rescue | The executor confirms each occurrence in order | Counting from periodic snapshots can lose events. Keep both transitions even when an action starts and ends in one frame |
| Candidate lists, countdown displays, ongoing effects | Maintain them on demand. Refresh on changes and declare a maximum delay for work that can wait | Give empty results a retry interval too. An arrival can wake the search early. Accumulate only the game time for which an effect was active, excluding pauses |

Each registration names a source, scene, actor scope, fields, timing and end condition. Core narrows the work by event and actor before reading fields. Share a value only for the same actor, decision phase and data revision. Invalidate affected values on mutation, across the original game call or after an action that may have changed them. Keep requests separate when meaning or freshness differs. Release the work when the last subscriber leaves.

### Fewer calls between C# and the game

**Keep the BepInEx C# interface.** Core deals with the IL2CPP game. Authors receive values with a source and a defined lifetime. Compiling the entire plugin ahead of time would still leave the game calls in place. Each of the following steps can be reversed independently.

1. **Share ordinary reads.** Read an NPC's state once for several comparisons within a decision. Carry values already available at completion in the event itself. Core should keep no per-NPC update hook alive for an idle feature.
2. **Read selected fields directly.** For example, `npc.State` calls a game method while `npc._state` exposes a field. Consider direct C# reads of enums, numbers and flags only when the two paths have the same meaning on the current build and no patch changes the result. Check the game build, type, field offset and size at load time. Cache the layout only for that load. Check object lifetime on the main thread before reading. Drop stale records on despawn, reuse, scene change or save change. Extensions and saves never receive addresses.
3. **Consider a native batch only if filtering remains expensive.** An optional C++ library could accept a batch of values and return candidate IDs. A call per actor or field would eat into the savings. Once a C# `Update` patch runs, the cost of entering C# has already been paid. Prefer removing idle hooks or listening for specific events. Any filtering before entry into C# must be confined to callbacks Core controls and preserve the game and other mods' execution.

Use the game or provider API for positions, visibility, navigation, computed properties and state transitions. An unknown build, a layout mismatch, a change in relevant patches or a missing native library should leave the ordinary API available for the affected reads. If that API is also missing, report the gap. An actor with unknown availability is never assumed free. Disabling acceleration must leave saves and gameplay rules intact.

### Adopting Core in existing mods

| Starting point | What moves to Core | What stays with the mod |
|---|---|---|
| Seating and rescue, status display, restricted areas, leash travel | A shared query for unconsciousness, time remaining, helper and patient | Seating runs the rescue. The access provider issues and revokes permissions. The original rescue path still works without a separate NPC dispatcher |
| Devices, bells and companions | Sound events and confirmed listeners, delivered only to relevant subscribers | Per-device settings, volume, occlusion and exclusions. Each source keeps its existing fallback when there is no investigation provider |
| Quests, companions, seating and phone | Active actors, protected actions and pause scopes. Track demand separately for each game method | Story progression, following, carrying and page-specific pause exceptions. Closing a page releases only its own pause |
| Running, tail equipment and Light Step | Contributions to one movement cost calculation, applied and restored by one executor | Posture, equipment and ability rules. Handle capacity, recovery and additional charges separately |

Check protocol version and scope per feature. Existing standalone versions retain their original paths. Once all requirements are ready, switch between actions, keeping one active route per source. On failure, release this attempt's claims and temporary changes. Never replay a completed action through the old route. Falling back to ordinary reads does not require a change of executor.

### Lessons from a community Cheat Engine table

Static inspection of AleDerXan's *Gameplay Tweaks & Mechanics Mod* (F95 #1144) suggests two ideas from its `.ct` file. Core requires neither Cheat Engine nor the table.

- **Answer frequent queries inside the game process.** One check in the table uses a flag and an expiry time. An equipment provider could compute a result when gear or settings change, then publish the value, actor, revision and invalidation rules. Subsequent queries reuse that result. If a mod can change gear without notification, shorten the lifetime or read the current state on demand.
- **Look for candidates on a separate schedule.** The external Lua script checks for relevant sounds or actions before processing NPCs and reuses recent observations from the game. A populated list has separate intervals for rebuilding and visiting it. An empty list can prompt another search every 50 ms. Core should give empty results a retry interval and use elapsed time for ongoing effects. In-game patch timings miss some external script work, so these observations cannot establish which implementation is faster.

### How to assess the change

Future comparisons should hold the scene, population, gameplay, response deadlines, installed mods and diagnostics constant. Examine idle play, a single event and concurrent actions separately. Compare the existing path, shared reads, direct field reads and an optional native batch in sequence. Record C# entries per frame, field reads, candidate counts, notifications, event latency and the distribution of frame times. Timings of outer game methods include nested work. Avoid adding them together. Revert a step if it loses a hearing event, dispatches two helpers, charges for paused time or leaves changes behind after cancellation.

## Questions for the first milestone

1. What evidence is enough to recover an ambiguous item ID? What choices should the player get if evidence is missing?
2. How should checkout recover when another mod refuses delivery after payment? Can a provider supply a reversible delivery step?
3. Could two authors implement the vending machine and quest sides from this contract alone? Which field is missing?
