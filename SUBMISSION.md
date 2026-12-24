# CSS Assignment Submission
Name: Shettima Abba
Assignment number: 3.4
GitHub repository URL: https://github.com/shetimaabba/module03_assignment3.4
Live preview URL: [paste your 3.4 live preview URL here]
Compulsory platform: X
Direct social post URL: [paste your 3.4 X post link here]

## What I built
I added full Flexbox and Grid layouts: a Flexbox header nav and hero (text +
stat cards), a CSS Grid product section using `grid-template-areas` (laptop,
keyboard, mouse), a Grid pricing section with equal-height cards, a Flexbox form
row, and a 3-column Grid footer. All sections collapse responsively on tablet
and mobile.

## What I learned (at least three points)
1. Flexbox is 1D (one main axis)  ideal for navs, button rows and card
   internals. `justify-content` aligns on the main axis, `align-items` on the
   cross axis.
2. Grid is 2D  `grid-template-areas` names regions so I can place the product
   cards and the spanning heading declaratively, and change the layout for
   mobile by redefining the area map.
3. `gap` on flex/grid containers replaces margin hacks and does not collapse
   like vertical margins do.
4. `flex: 1` / `flex-grow` lets an input grow to fill available space in a form
   row; `margin-top: auto` inside a flex column pushes buttons to the bottom of
   pricing cards so they align.

## Biggest problem and how I fixed it
The product cards didn't sit in the intended row because the section heading
was taking a grid cell. I added `grid-template-areas` with a `title` row
spanning all three columns, then assigned each product an explicit `grid-area`
using `:nth-of-type()`, so the cards line up and collapse to a single column on
mobile.

## Evidence
- Screenshots: evidence/before-3.4.png, evidence/after-3.4.png
- Required exercise/game proof: evidence/css-diner.png + evidence/devtools-grid.png (show grid overlay in DevTools)
- Relevant report file: ANSWERS.md