# Trench Crusade Dice Calculator

A browser-based probability calculator for Trench Crusade Success Rolls and Injury Rolls. Select your modifiers to see the chance of each possible outcome before making a roll.

The calculator is contained in a single `index.html` file. It works on desktop and mobile, runs entirely in your browser, and can be used offline.

## How to use it

Open the hosted calculator, or download `index.html` and open it in your browser. JavaScript must be enabled.

1. Select **Success Roll** or **Injury Roll** from the **Roll** dropdown.
2. Select a **Dice modifier**, from **−5D** to **+5D**.
3. For Injury Rolls, select the target's **Armor** and the **Weapon bonus**, then check any applicable options: **Armour Piercing**, **Ignores Armor**, or **Bloodbath**.
4. Read the outcome probabilities. Results update automatically when you change a setting.
5. Click **Roll dice** to make the selected check. The dice animate, then show the kept dice with outlines and the discarded dice dimmed. The final total and outcome appear below the dice, and the matching outcome is highlighted in the probability table.

Click **Roll again** to repeat the check. Changing a setting clears the previous result. Controls are briefly disabled while the dice are rolling so the result matches the selected check. If your device requests reduced motion, the result appears immediately without the rolling animation.

The line above the results shows the dice pool, which dice are kept, and the applicable modifiers. Your selections are saved in your browser when local storage is available.

## Dice modifiers

A dice modifier changes the number of dice rolled and which dice are kept. It does not directly add to or subtract from the total.

| Modifier | Effect |
|---|---|
| 0D | Roll the normal dice pool and add all dice. |
| +XD | Roll X extra dice and keep the highest dice from the pool. |
| −XD | Roll X extra dice and keep the lowest dice from the pool. |

Success Rolls and normal Injury Rolls keep **two dice**. Bloodbath Injury Rolls keep **three dice**.

For example, a normal roll at **+1D** rolls 3d6 and keeps the highest two dice. A Bloodbath roll at **−1D** rolls 4d6 and keeps the lowest three dice.

## Success Rolls

Success Rolls start with **2d6**. After applying the dice modifier and adding the two kept dice:

| Total | Outcome |
|---|---|
| 6 or less | Failure |
| 7 or more | Success |

Only the dice modifier applies to Success Rolls. Armor, weapon bonuses, Armour Piercing, Ignores Armor, and Bloodbath apply to Injury Rolls, so those controls are hidden when Success Roll is selected.

An unmodified Success Roll has a **58.33%** chance of success. At **+1D**, that rises to **80.56%**.

## Injury Rolls

Normal Injury Rolls start with **2d6**. Apply the dice modifier, add the two kept dice, and then apply the effective armor penalty and weapon bonus.

| Final total | Outcome |
|---|---|
| 1 or less | No Effect |
| 2–6 | Minor Hit |
| 7–8 | Downed |
| 9 or more | Out of Action |

### Armor and weapon options

| Control | Effect |
|---|---|
| Armor | Applies a flat penalty of 0, −1, −2, or −3 to the dice total. |
| Weapon bonus | Adds a flat bonus of 0, +1, or +2 to the dice total. |
| Armour Piercing | Reduces the armor penalty by 1. For example, −2 becomes −1. It cannot turn armor into a positive bonus. |
| Ignores Armor | Treats the armor penalty as 0. Takes precedence over Armour Piercing if both are checked. |
| Bloodbath | Starts with 3d6 and keeps three dice after applying the dice modifier. Armor and weapon modifiers still apply. |

The final total is calculated as:

```text
Sum of kept dice + effective armor modifier + weapon bonus
```

For example, select **+1D**, **−2 Armor**, a **+1 Weapon bonus**, and **Armour Piercing**. The calculator rolls 3d6 and keeps the highest two dice. Armour Piercing changes the armor penalty to −1, which cancels the +1 weapon bonus, giving a net flat modifier of 0. The chance of Out of Action is **52.31%**.

### Bloodbath

Check **Bloodbath** to use a base pool of three dice instead of two. Dice modifiers still add extra dice, but three dice are kept:

- **0D:** Roll 3d6 and add all three dice.
- **+2D:** Roll 5d6 and add the highest three dice.
- **−2D:** Roll 5d6 and add the lowest three dice.

A Bloodbath roll with no dice modifier, armor penalty, or weapon bonus has a **74.07%** chance of Out of Action.

## About the probabilities

The calculator accounts for every possible dice result, including how often each result can occur. It calculates exact probabilities rather than estimating them with simulated rolls.

The **Roll dice** button makes a separate random roll using your selected settings. Rolling does not change the calculated probabilities, and the highlighted percentage is the chance of the outcome category, not the exact dice combination.

Percentages are displayed to two decimal places and may not add up to exactly 100% due to rounding. Very small nonzero chances are shown as **<0.01%**, and chances above 99.99% but below certainty are shown as **>99.99%**.

This calculator implements the roll rules described above. It does not automatically account for other abilities, rerolls, or special rules.

## Running and hosting

No installation, build process, external libraries, or server-side code is required. Open `index.html` directly, or serve it through any static website host.

For GitHub Pages, place `index.html` in the repository root, then open **Settings → Pages** and publish from the **main** branch using **/(root)** as the source folder.

## About this project

This is an unofficial fan-made tool for players of Trench Crusade. It is not affiliated with or endorsed by the game's creators.
