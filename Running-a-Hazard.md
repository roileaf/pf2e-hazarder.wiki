This page is for GMs. For the players' side, see [[Disabling a hazard|Disabling-a-Hazard]].

## When it is triggered

A complex hazard uses its reaction when something triggers it, then rolls initiative. When an encounter starts with a hazard in it, or a hazard joins one that is running, Hazarder asks whether to post that reaction.

![The question whether to post the hazard's reaction](https://raw.githubusercontent.com/wiki/roileaf/pf2e-hazarder/images/trigger-prompt.png)

- **Post reaction** puts it in chat, followed by any other ability its text names.
- If the reaction calls for a Strike, click the creature it targets and the Strike is rolled. If the reaction could use more than one Strike, choose which at the top. With **Later**, you get a card with the Strike's buttons instead.
- The reaction and its Strike cost none of the hazard's actions.

![Choosing the Strike and the target for a reaction](https://raw.githubusercontent.com/wiki/roileaf/pf2e-hazarder/images/aim-reaction.png)

![The Strike a reaction calls for, saved for later](https://raw.githubusercontent.com/wiki/roileaf/pf2e-hazarder/images/strike-later.png)

Once the reaction is posted, you aren't asked again until the hazard is reset. To always post the reaction, or never be asked, see [[Settings]].

## Its turn

When the hazard's turn comes, a turn card appears in chat. Only GMs see it.

![The turn card](https://raw.githubusercontent.com/wiki/roileaf/pf2e-hazarder/images/turn-card.png)

From top to bottom:

- **Actions.** The diamonds show how many actions are left. Click one to spend up to it, or the last spent one to give it back.
- **Stats.** AC, saves, Hardness, hit points, Broken Threshold (BT), immunities, weaknesses and resistances. **Details** has the description, Stealth, the disable text and the reset. Click **Stats** to fold the block; it stays that way on every card.
- **The routine**, with buttons for the saves it asks for.
- **Strikes**, with a button for each attack bonus, damage and critical damage. The highlighted one is [next](#multiple-attack-penalty).
- **What it has rolled this turn.**
- **Its other abilities.** Click one to read it, or the speech bubble to post it to chat.

In the card's header, the i opens the hazard's sheet and the tools bring the disable tracker to the bottom of the chat.

### A shorter card, or none

If that is more than you need, change **Hazard turn card** in the [[Settings]]. The short card has just the actions and Strikes:

![The short turn card](https://raw.githubusercontent.com/wiki/roileaf/pf2e-hazarder/images/turn-card-short.png)

Turned off, no card is posted. Actions are still counted on the hazard's row in the combat tracker, and abilities at the end of its turn are still posted. This needs version 1.2.0 or newer.

### Strikes

Click an attack bonus, then click a creature. That targets it and rolls the Strike.

![Choosing who the Strike is aimed at](https://raw.githubusercontent.com/wiki/roileaf/pf2e-hazarder/images/aim.png)

- Player characters come first, the nearest at the front. Creatures the hazard has already attacked this turn have a tick and come last.
- Point at a creature to light up its token on the map.
- The distance is red when the creature is beyond the Strike's reach or range. Many hazards only describe their reach in their text. Then nothing turns red.
- If you have already targeted a creature yourself, you aren't asked.

The Strike is then listed on the turn card with its result. A hit gets a **Roll damage** button, aimed at that creature, and a tick once the damage is rolled.

### Multiple attack penalty

The attack button that fits the number of Strikes made this turn is highlighted. It starts again at the first one on the hazard's next turn. In the target window that button has an outline, and you can switch to another before you roll.

- Some hazards take no penalty, and say so in their text. The first button then stays highlighted.
- When the text makes it depend on something, such as attacking the same creature twice, no button is highlighted and you decide.
- A reaction's Strike doesn't count.

### Saves

Target the creatures first, then click a save button. Saves made against the hazard are listed on the turn card with their results. A save from the routine costs one action for each target.

### Counting actions

Strikes, saves from the routine and actions posted to chat are counted for you, also when you use them from the hazard's sheet. Reactions, passive abilities and rerolls cost nothing. When no actions are left, the buttons that need one lock. If you need one anyway, click the last spent diamond to give an action back.

The same diamonds are on the hazard's row in the combat tracker, and you can click them there too.

![The hazard's actions in the combat tracker](https://raw.githubusercontent.com/wiki/roileaf/pf2e-hazarder/images/combat-tracker.png)

### End of the turn

Some routines say that something happens at the end of the hazard's turn. The turn card reminds you, and when you move on to the next turn that ability is posted for you. If you already posted it during the turn, it isn't posted again.

## Without an encounter

Right-click a hazard's token. Two buttons are added on the right:

![The two buttons Hazarder adds to a hazard's token](https://raw.githubusercontent.com/wiki/roileaf/pf2e-hazarder/images/hud.png)

- **The lightning bolt** triggers the hazard and posts its reaction. For a simple trap, that is all you need.
- **The tools** post the disable tracker, so the party can try to disable the hazard before it goes off. Click **Show to players** on it.

![A Hidden Pit's reaction, posted from its token](https://raw.githubusercontent.com/wiki/roileaf/pf2e-hazarder/images/pit-reaction.png)

## Damaging a hazard

The tracker follows the hazard's hit points. When damage takes it to its Broken Threshold or to 0, you are asked whether that disables it.

![The question when a hazard is broken](https://raw.githubusercontent.com/wiki/roileaf/pf2e-hazarder/images/broken.png)
