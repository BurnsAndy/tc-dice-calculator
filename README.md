# Trench Crusade Dice Calculator

An unofficial browser-based calculator and dice roller for Trench Crusade Success Rolls and Injury Rolls, based on the Digital Rulebook v1.1.

Select the check and its modifiers to see exact outcome probabilities, then roll the selected dice pool with an animation. The calculator is contained in a single `index.html` file, works on desktop and mobile, and runs offline without external libraries.

## How to use it

1. Open the hosted calculator, or download `index.html` and open it in a browser with JavaScript enabled.
2. Select **Success Roll**, **Injury — SIMPLE**, or **Injury — ADVANCED**.
3. Set **Net Success Dice** or **Net Injury Dice**, from **−6D** to **+6D**, after cancelling opposing dice modifiers. The two settings are remembered separately.
4. For Simple Injury, enter total armour, a flat weapon bonus, and any applicable basic options. For Advanced Injury, enter the armour and shield components separately and select the applicable special rules.
5. Read the probabilities, or click **Roll dice**. Results update automatically when you change a setting.

During a roll, kept dice are outlined and discarded dice are dimmed. The final total and result appear beneath the dice, and the matching probability-table row is highlighted. The percentage is the chance of that outcome category, not the exact dice combination.

**Roll again** makes another independent roll. It does not track whether an in-game re-roll is allowed or has already been used. Changing a setting clears the last result. Controls are briefly disabled during the animation, and keyboard focus returns to the roll button unless you move focus elsewhere. Reduced-motion preferences skip the rolling animation.

Success Roll is the default on a first visit or when no saved settings are available. Selections are saved in local browser storage when available, including the selected roll type, and are restored on your next visit. Previously saved settings are migrated into the corresponding roll type; the other roll type starts at 0D.

Versioned Simple saves remain Simple when restored, including older saves with Armour Piercing or Ignore Armour retained from Advanced. These effects stay inactive until Advanced is selected; the saved Advanced settings are preserved. Earlier development versions used the same save format before and after those effects moved to Advanced, so migration honours the explicitly saved mode rather than guessing from checked options. To use either effect, select Advanced and check its settings.

Original, unversioned Injury saves with Armour Piercing or Ignore Armour enabled open in Advanced so those effects remain active. For an original basic Injury save promoted this way, its active flat bonus moves with the check, without activating unrelated hidden Advanced options.

## Dice modifiers

A dice modifier changes the size of the pool and which dice are kept. It does not directly change the final total.

- **0D:** Roll the base pool and add all dice.
- **+XD:** Roll X extra dice and keep the highest dice.
- **−XD:** Roll X extra dice and keep the lowest dice.

The ±6D range is the calculator's supported input range, not a game-wide limit.

Success Dice and Injury Dice are different modifiers. A weapon's `+DICE` modifier applies to its attack Success Roll, while `+INJURY DICE` applies to its Injury Roll. Include all applicable effects in the appropriate net input.

## Success Rolls

Success Rolls keep two dice. The table shows three mutually exclusive outcomes:

| Total | Outcome |
|---|---|
| 2–6 | Failure |
| 7–11 | Success |
| 12+ | Critical Success |

**Any success (7+)** combines Success and Critical Success. At 0D, the chances are 41.67% Failure, 55.56% Success, and 2.78% Critical Success, giving a combined success chance of 58.33%.

For an attack, Critical Success normally adds **+1 Injury Die** to the subsequent Injury Roll. A weapon with the **CRITICAL** keyword adds **+2 Injury Dice instead of +1**. The roller displays a reminder after a critical result; you must add that bonus to Net Injury Dice manually. Switching roll types does not automatically carry over attack dice or apply a critical bonus.

Risky Success Rolls use the same probabilities; resolve their activation-ending consequences separately. Armour, shield, flat injury modifiers, and the Injury Roll checkboxes do not affect Success Rolls.

## Injury Rolls

### Simple or Advanced?

**SIMPLE** keeps Injury Rolls compact for quick checks. It has:

- Net Injury Dice, from −6D to +6D.
- Total ordinary armour penalty, from 0 to −3. Include any shield in this total.
- Flat weapon bonus: 0, +1, or +2.
- A Bloodbath checkbox.

**ADVANCED** adds Armour Piercing, Ignore Armour, separate armour and shield inputs, an IMPERVIOUS checkbox for each component, DEADLY, and an Other flat Injury Modifier input from −6 to +12. Use it for mixed protection, armour/shield totals before the final −3 cap, and additional flat modifiers.

Advanced-only settings, including Armour Piercing and Ignore Armour, are ignored in Simple mode even if they were previously selected. They are preserved for when you switch back to Advanced. **Simple total armour and Advanced armour/shield components are remembered separately**, so changing a total in Simple cannot overwrite the armour component in Advanced. The Simple weapon bonus and Advanced flat modifier are also separate. Injury Dice and Bloodbath are shared between the two Injury modes. Success Dice remain separate from Injury Dice.

When upgrading older saves that had one shared armour field, that value is retained for Advanced. Simple starts with that value for an older Simple save, or with the combined armour and shield penalty (capped at −3) for a save that opens in Advanced. After migration, each mode remembers its own armour value.

### Base dice pool

| DEADLY | Bloodbath | Dice kept |
|---|---|---:|
| Off | Off | 2 |
| On | Off | 3 |
| Off | On | 3 |
| On | On | 4 |

Extra Injury Dice are added to that base pool. For example:

- Bloodbath at +2D rolls 5d6 and keeps the highest three.
- DEADLY at −1D rolls 4d6 and keeps the lowest three.
- DEADLY and Bloodbath at +6D roll 10d6 and keep the highest four.

You must determine whether Bloodbath is available. Under the normal v1.1 rule, it costs six Blood Markers, or three if the target is Down. Special rules can reduce the cost, but not below two. The calculator does not track marker spending or eligibility.

### Advanced armour, shields, and flat modifiers

| Control | What to enter or select |
|---|---|
| Armour modifier (before cap) | The combined applicable armour characteristic and armour penalty, from 0 to −3, excluding the separate shield input. |
| Shield modifier | 0 or −1. Do not include it again in the armour input. |
| Other flat Injury Modifier | The net flat modifier from weapons or other non-armour sources, from −6 to +12. This is not an Injury Dice modifier. |
| Armour is IMPERVIOUS | Select when the protection entered in the armour field has IMPERVIOUS. |
| Shield is IMPERVIOUS | Select independently when the shield has IMPERVIOUS, such as a Holy Icon Shield. |
| Ignore Armour | Removes ordinary armour and shield penalties. Protection from an IMPERVIOUS component remains. |
| Armour Piercing | Reduces the remaining combined armour/shield penalty by 1, stopping at 0. IMPERVIOUS does not prevent Armour Piercing in v1.1. |

If both Ignore Armour and Armour Piercing are checked, the calculator first removes unprotected armour and shield penalties, then reduces any remaining protected penalty by 1.

After applying those effects, it combines the remaining armour/shield penalty with **Other flat Injury Modifier**, then caps the final penalty at **−3**. The cap applies after all flat modifiers have been combined. Positive modifiers are not capped at +3.

```text
Applied flat modifier = maximum of (−3, effective armour + effective shield + other flat modifier)
Final total = sum of kept dice + applied flat modifier
```

Examples:

- **−2 armour, +1 flat modifier, Armour Piercing:** effective protection is −1, giving a net flat modifier of 0.
- **−2 IMPERVIOUS armour, Ignore Armour:** the −2 penalty remains.
- **−2 IMPERVIOUS armour, Armour Piercing:** the penalty becomes −1.
- **−2 ordinary armour, −1 IMPERVIOUS shield, Ignore Armour:** armour is removed and the shield's −1 remains.
- **−3 armour, −1 shield, +1 flat modifier:** the uncapped −4 combines with +1 to give a final modifier of −3.

The Advanced armour field and its IMPERVIOUS checkbox treat that field as one component. If a model has mixed protected and unprotected armour sources beyond the separate shield, resolve those sources manually before entering effective values; do not apply the same keyword adjustment twice. The calculator does not validate whether a particular equipment combination is legal. Simple mode always treats its total armour penalty as ordinary, non-IMPERVIOUS protection.

**Net Injury Dice must already reflect keyword effects.** Ignore Armour can also remove armour-derived negative Injury Dice, unless protected by IMPERVIOUS or a specific exception. The calculator does not track the sources of individual dice modifiers and cannot remove those dice automatically. It also does not remove non-armour modifiers entered in Other flat Injury Modifier.

### Injury Table results

| Final total | Raw result |
|---|---|
| 1 or less | No Effect |
| 2–6 | Minor Hit |
| 7–8 | Down |
| 9 or more | Out of Action |

These are **raw Injury Table results before result-changing effects**. Resolve TOUGH, GOLEM, Standfast, or other applicable rules after consulting the table. For example, TOUGH changes the first Out of Action result to Down, while GOLEM normally changes Out of Action to Down except against Bloodbath.

The calculator does not track model state, Blood Markers, extra markers from FIRE/GAS/SHRAPNEL, automatic hits, FUMBLE, scatter, or other effects outside the selected check. Include ordinary dice modifiers, such as the melee bonus against a Down target, in Net Injury Dice yourself.

## Calculation method

Probabilities account for all possible dice results and their frequencies. They are calculated exactly rather than estimated by repeatedly simulating rolls. The Roll dice button makes a separate random roll using the same selection and modifier rules.

Percentages are rounded to two decimal places and may not add up to exactly 100%. Very small nonzero probabilities display as **<0.01%**, and probabilities above 99.99% but below certainty display as **>99.99%**.

## Running and hosting

No installation, build process, external assets, or server-side code is required. Open `index.html` directly or use any static website host.

For GitHub Pages, place `index.html` in the repository root, then open **Settings → Pages** and publish from **main**, using **/(root)** as the source folder.

## Rules reference and project status

This implementation follows the **Trench Crusade Digital Rulebook v1.1**: Success Rolls and dice modifiers (pp. 13–14), Injury Rolls and Bloodbath (pp. 22–23), Armour Piercing (p. 24), DEADLY and CRITICAL (p. 25), Ignore Armour and IMPERVIOUS (p. 26), and TOUGH (p. 27). Find the official rules at [trenchcrusade.com](https://www.trenchcrusade.com/the-game/).

This is an unofficial fan-made tool, not affiliated with or endorsed by the game's creators. It is a calculator for selected checks, not a complete implementation of every faction, equipment, campaign, or scenario rule.
