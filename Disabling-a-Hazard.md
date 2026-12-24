The disable tracker is a card in chat that lists each way to disable the hazard. It appears when the encounter starts, at first only for the GM. On the other creatures' turns, it comes back to the bottom of the chat if it has scrolled away.

## For players

![The tracker as a player sees it](https://raw.githubusercontent.com/wiki/roileaf/pf2e-hazarder/images/tracker-player.png)

The card appears once your GM shows it to you.

1. Select your token. Without one selected, your assigned character rolls.
2. Click the check you want to try.

The card shows what each check needs:

- **Trained**, **Expert** and so on: the proficiency rank you need in that skill.
- **Action symbols**: how many actions one attempt takes, when it is more than one. Hazarder doesn't spend your actions for you.
- **The DC**, if your GM shows DCs to players.

Each green dot is a success the party has earned. You don't see how many the hazard needs.

## How checks count

| Result | What it does |
|---|---|
| Critical success | Two successes |
| Success | One success |
| Failure | Nothing |
| Critical failure | No success, and the GM is asked whether to post the hazard's reaction |

![The question after a critical failure](https://raw.githubusercontent.com/wiki/roileaf/pf2e-hazarder/images/critfail.png)

A reroll replaces the first result.

Some checks earn their successes together. The tracker then shows one shared total above them.

![Two checks that share three successes, each taking two actions](https://raw.githubusercontent.com/wiki/roileaf/pf2e-hazarder/images/tracker-group.png)

### Checks rolled another way

Players can also roll from a check in chat or from their sheet. If the skill and DC match one of the hazard's checks, the result is counted. When it fits more than one hazard or part, the GM chooses:

![Choosing which hazard a check is for](https://raw.githubusercontent.com/wiki/roileaf/pf2e-hazarder/images/picker.png)

If a check was rolled while no GM was online, the GM finds an **Apply to hazard…** button on it later.

## For GMs

### Showing it to the players

Only you see the tracker at first, so it doesn't give a hazard away. Once the party knows how to disable it, click **Show to players**. This needs version 1.2.0 or newer; before that, everyone sees the tracker right away.

![The tracker before the players see it](https://raw.githubusercontent.com/wiki/roileaf/pf2e-hazarder/images/tracker-unseen.png)

To hide it again, click the crossed-out eye at the bottom of the card. Resetting the hazard hides it too.

Until then, players can still try something: click the speech bubble beside a check to post just that one. Rolls that match a check count either way.

To show the tracker right away, or post it only when you want it, change **Disable tracker** in the [[Settings]].

### Its buttons

![The tracker as the GM sees it](https://raw.githubusercontent.com/wiki/roileaf/pf2e-hazarder/images/tracker-gm.png)

You also see the hazard's actions, every success it needs, its stats, and these buttons:

| Button | What it does |
|---|---|
| Speech bubble, beside a check | Posts that check to chat for players to click |
| Circles, beside a check | Click to add a success by hand. When all are filled, a click empties them |
| Crossed-out eye | Hides the tracker from the players |
| Hammer | Marks the hazard, or that part of it, destroyed or disabled |
| Arrow back | Undoes the last change |
| Two arrows | Resets the hazard, after showing its reset text |
| Pencil | Opens the hazard's plan |

To change what the checks need, see [[Hazard plans|Hazard-Plans]]. Resetting clears the successes and arms the hazard again. It doesn't restore its hit points.

When every part is disabled, the hazard is too:

![A disabled hazard](https://raw.githubusercontent.com/wiki/roileaf/pf2e-hazarder/images/tracker-disabled.png)

Its turns are then skipped. You can also have it removed from the encounter: see [[Settings]].

If a hazard has several parts, such as four pillars, each has its own checks. Disabling a part can also take away some of the hazard's actions.
