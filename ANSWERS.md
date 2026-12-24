# CSS Assignment 3.4  Flexbox & Grid

## 1. Flexbox (1-dimensional layout)
Flexbox arranges items along a single main axis (row or column).
Where I used it:
- **Header nav**: `.header-inner { display: flex; justify-content: space-between; }`
  pushes the brand left and nav right. `nav ul` is a flex row for links.
- **Hero**: `.hero-inner { display: flex; gap: 3rem; }` puts text left and
  stat cards right. On mobile `flex-direction: column` stacks them.
- **Stat cards**: `.hero-stats { display: flex; flex-direction: column; }`.
- **Form row**: `.form-row { display: flex; align-items: flex-end; }` keeps
  the input and button on one line, with `flex: 1` letting the input grow.
- **Buttons**: `.hero-actions { display: flex; gap: 1rem; flex-wrap: wrap; }`.

Key properties used: `display: flex`, `flex-direction`, `justify-content`,
`align-items`, `gap`, `flex: 1`, `flex-wrap`.

## 2. CSS Grid (2-dimensional layout)
Grid handles rows *and* columns at once.
Where I used it:
- **Products**: `display: grid; grid-template-columns: repeat(3, 1fr);` plus
  `grid-template-areas: "title title title" "laptop keyboard mouse";`  the
  heading spans the full row and each product gets a named area.
- **Pricing**: `display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.5rem;`
  with `align-items: stretch` so all cards match height.
- **Footer**: `grid-template-columns: repeat(3, 1fr); gap: 2rem;`.

Key properties used: `display: grid`, `grid-template-columns`,
`grid-template-areas`, `gap`, `align-items`, `grid-area`.

## 3. Flexbox vs Grid  when to use which
- Use **Flexbox** for 1D content (nav bars, button rows, card internals) where
  items flow along one axis.
- Use **Grid** for 2D page structure (product/pricing sections, footer columns)
  where you need both row and column control, especially with named areas.

## 4. Responsive behaviour
At `max-width: 768px`:
- `.products` switches to a single-column area map.
- `.pricing-grid` and `.footer-grid` become `1fr`.
- `.form-row` stacks vertically and the button spans full width.
At `max-width: 900px`, `.hero-inner` stacks and `.hero-stats` wraps into a row.

## 5. Problem solved
The featured product initially overlapped its neighbours because grid areas
weren't assigned. I fixed it by giving each `.product:nth-of-type(n)` an
explicit `grid-area` (`laptop`, `keyboard`, `mouse`) matching the
`grid-template-areas` map, so Grid places them in the correct cells and they
collapse cleanly on mobile.