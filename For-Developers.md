Other modules can read hazards and act on them.

`game.modules.get('pf2e-hazarder').api`:

- `hazards()` — the hazards being tracked (in combat, or active on the viewed scene); for players, only those whose disable tracker they are shown. Each is `{ tokenUuid, tokenId, name, status, disabled, options }`, and each open disable option is `{ instanceKey, instanceLabel, disableId, skill, label, dc, minRank, actions, traits, have, successesLeft, pooledWith }`. `dc` is null for players when PF2e hides DCs. `pooledWith` lists the other options whose successes count toward the same total.
- `hazard(tokenDoc)` — the same for one token, or `null` if it isn't a tracked hazard.
- `peek(tokenDoc)` — the same for any hazard token, also one that hasn't been started yet, with `started` (whether it is tracked). It saves nothing and posts nothing. While the tracker is kept from players, `hazard` and `peek` give them no options.
- `pool(tokenDoc)` — the actions of the turn this hazard is taking right now, `{ total, spent, left, canSpend }`; `null` when it isn't its turn, and for players. `canSpend` is false once the turn card that keeps the count was deleted.
- `spend(tokenDoc, actions)` — GM only: spends that many of those actions by hand, or gives them back when negative. Resolves to whether the count changed. Strikes and actions the hazard posts to chat are counted without it.
- `canAttempt(actor, option)` — `{ ok, reason, rank }`; `reason` is `'no-statistic'` or `'rank-too-low'`.
- `rollDisable({ tokenUuid, instanceKey, disableId, actor, rollParams })` — rolls the option as `actor`; the result is applied to the hazard automatically. `rollParams` go to the PF2e roll (`{ event }`, `{ skipDialog: true }`).

Hazard state lives on the token (`flags.pf2e-hazarder.state`): an `updateToken` hook with that flag changed means the answers above have changed.
- `openPlan(actor)` — opens the plan window for that hazard. Meant for GMs.

`peek`, `pool`, `spend` and an option's `actions` need version 1.0.0 or newer.
