**Duration:** 1 week (4 teaching days) | **Study time:** 12–16 hours | **Prerequisite:** [[Week-02-HTML5]]

> **Goal this week:** Take the Week 2 HTML site (Home, About, Contact, Projects/Tables) and make it look clean, readable, and responsive — **without changing the HTML structure** unless a class/id is needed for styling.

---

## Learning Objectives

By the end of this week, the student will be able to:

- Link an external stylesheet and style a multi-page site consistently
- Use selectors, colors, typography, and the box model with confidence
- Build layouts with **Flexbox** and **CSS Grid**
- Make pages usable on phone and desktop (basic responsive design)
- Explain why CSS should live in a separate file

---

## Concepts to Teach

| Day | Focus | Key skills |
|-----|--------|------------|
| **1** | CSS foundations | Linking CSS, selectors, colors, fonts, spacing basics |
| **2** | Box model & polish | Margin, padding, border, `box-sizing`, forms/tables styling |
| **3** | Flexbox layouts | Navbar, card rows, centering, `gap` |
| **4** | Grid + responsive | Simple grid, media queries, final polish + deploy optional |

---

## How Days Work

Each day has:

1. **Teach** — concepts for the day  
2. **Do together** — guided practice  
3. **Student work** — independent exercise  
4. **Deliverable** — something visible in the browser  
5. **Homework** — short follow-up

**Session format:** ~90 minutes live (concept → guided → independent → demo)

**Project folder (suggested):**

```
my-site/
  index.html
  about.html
  contact.html
  projects.html   (or wherever the table lives)
  styles.css      ← create this on Day 1
```

Link CSS on every page:

```html
<link rel="stylesheet" href="styles.css" />
```

---

# Day 1 — CSS Foundations (Selectors, Colors, Typography)

**Theme:** “Make text look like a real website.”

## Teach

| Topic | What to cover |
|-------|----------------|
| What CSS is | HTML = structure, CSS = appearance |
| Ways to add CSS | Prefer **external** `styles.css` (avoid inline for now) |
| Selectors | Element (`h1`), class (`.card`), ID (`#main`) — prefer classes |
| Colors | Named colors, hex (`#1a1a1a`), `background-color`, `color` |
| Typography | `font-family`, `font-size`, `font-weight`, `line-height`, `text-align` |
| Simple spacing | `margin`, `padding` intro (deep dive Day 2) |
| DevTools | Inspect element → Styles panel → live tweaks |

## Do Together (25 min)

1. Create `styles.css`
2. Link it on `index.html` and `about.html`
3. Style:

```css
body {
  font-family: Georgia, "Times New Roman", serif;
  color: #222;
  background-color: #f7f7f5;
  line-height: 1.6;
}

h1 {
  color: #0f3d2e;
  font-size: 2rem;
}

a {
  color: #0b6e4f;
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}
```

4. Add a class to the header and style it:

```html
<header class="site-header">...</header>
```

```css
.site-header {
  background-color: #0f3d2e;
  color: #fff;
  padding: 1rem;
}

.site-header a {
  color: #fff;
  margin-right: 1rem;
}
```

## Student Work (Day 1)

| Task | Details |
|------|---------|
| 1 | Link `styles.css` on **all** pages |
| 2 | Style `body`, headings (`h1`–`h3`), paragraphs, links |
| 3 | Style the shared header/nav so every page matches |
| 4 | Style the footer (smaller text, muted color, centered) |
| 5 | Commit: `Add base styles and shared header` |

## Day 1 Deliverable

- [ ] Site uses one shared `styles.css`
- [ ] Header/nav looks the same on every page
- [ ] Text is readable (good font size + line-height)
- [ ] Links have a hover state

## Day 1 Homework

- Change the color theme to **your own** 2–3 colors (keep contrast readable)
- Style the Home page welcome section with a larger `h1` and a short intro paragraph
- Read: [MDN CSS first steps](https://developer.mozilla.org/en-US/docs/Learn/CSS/First_steps)

## Day 1 Common Mistakes

- Forgetting to link CSS on every page  
- Using IDs for everything (`#title`) instead of classes  
- Tiny text / low contrast (gray on gray)  
- Putting CSS only in `<style>` on one page → other pages stay bare  

---

# Day 2 — Box Model (Spacing, Borders, Forms & Tables)

**Theme:** “Control space like a layout designer.”

## Teach

| Topic | What to cover |
|-------|----------------|
| Box model | Content → padding → border → margin |
| `box-sizing: border-box` | Make width include padding/border (set this globally) |
| Margin vs padding | Margin = outside; padding = inside |
| Borders & radius | `border`, `border-radius` |
| Width/max-width | Keep content readable (`max-width: 900px` on main) |
| Forms styling | Inputs, labels, buttons look clickable |
| Tables styling | Borders, header background, zebra rows (optional) |

**Global reset to start Day 2:**

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
}
```

## Do Together (25 min)

Style the main content area and the contact form:

```css
main {
  max-width: 900px;
  margin: 2rem auto;
  padding: 0 1rem;
}

label {
  display: block;
  margin-top: 1rem;
  margin-bottom: 0.25rem;
  font-weight: bold;
}

input,
textarea {
  width: 100%;
  padding: 0.6rem;
  border: 1px solid #ccc;
  border-radius: 6px;
  font: inherit;
}

button {
  margin-top: 1rem;
  padding: 0.7rem 1.2rem;
  border: none;
  border-radius: 6px;
  background-color: #0b6e4f;
  color: #fff;
  cursor: pointer;
}

button:hover {
  background-color: #085c42;
}
```

Then style the projects table:

```css
table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 1rem;
}

th,
td {
  border: 1px solid #ddd;
  padding: 0.75rem;
  text-align: left;
}

th {
  background-color: #0f3d2e;
  color: #fff;
}

tr:nth-child(even) {
  background-color: #f0f0ee;
}
```

## Student Work (Day 2)

| Task | Details |
|------|---------|
| 1 | Add global `box-sizing` and remove default body margin |
| 2 | Center page content with `max-width` + auto margins |
| 3 | Style **Contact form**: labels, inputs, textarea, button, focus state |
| 4 | Style **Projects table**: header row, cell padding, borders |
| 5 | Add spacing between sections (`margin-top` / `padding`) |
| 6 | Commit: `Style forms, tables, and page spacing` |

**Focus state (accessibility — required):**

```css
input:focus,
textarea:focus,
button:focus {
  outline: 2px solid #0b6e4f;
  outline-offset: 2px;
}
```

## Day 2 Deliverable

- [ ] Form looks usable and aligned
- [ ] Table is easy to read
- [ ] Content is not stuck to the edges of the screen
- [ ] Focus styles visible when tabbing through inputs

## Day 2 Homework

- Add a “card” look around the About section or Contact form (`background`, `padding`, `border-radius`, light `box-shadow` optional)
- Practice: draw the box model for one element (content / padding / border / margin)
- Play: [CSS Diner](https://flukeout.github.io/) — levels 1–8 (selectors practice)

## Day 2 Common Mistakes

- Confusing margin and padding  
- Setting fixed widths that break on phone  
- Removing `outline` on focus and not replacing it  
- Forgetting `border-collapse: collapse` on tables  

---

# Day 3 — Flexbox (Navbar & Layout Rows)

**Theme:** “Put things in a row (or column) without fighting the layout.”

## Teach

| Topic | What to cover |
|-------|----------------|
| Flex container vs items | Parent gets `display: flex` |
| Direction | `flex-direction: row` / `column` |
| Alignment | `justify-content`, `align-items` |
| Gap | Prefer `gap` over random margins between items |
| Wrap | `flex-wrap: wrap` for small screens |
| Practical use | Navbar links in a row; logo left / links right |

## Do Together (25 min)

Upgrade the header to a real navbar:

```css
.site-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.5rem;
}

.site-header nav {
  display: flex;
  gap: 1.25rem;
  flex-wrap: wrap;
}
```

Build a simple 3-card row on Home (add 3 short “feature” sections in HTML if needed):

```html
<section class="card-row">
  <article class="card">...</article>
  <article class="card">...</article>
  <article class="card">...</article>
</section>
```

```css
.card-row {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.card {
  flex: 1 1 220px;
  background: #fff;
  padding: 1rem;
  border-radius: 8px;
  border: 1px solid #e5e5e5;
}
```

## Student Work (Day 3)

| Task | Details |
|------|---------|
| 1 | Convert header to Flexbox (title/logo left, nav right) |
| 2 | Make nav links a horizontal flex row with `gap` |
| 3 | Add a card row on Home (or Projects) with 2–3 cards |
| 4 | Vertically center something simple (e.g. empty-state message) using flex |
| 5 | Commit: `Add Flexbox navbar and card layout` |

## Day 3 Deliverable

- [ ] Navbar uses Flexbox and looks intentional
- [ ] At least one multi-item row uses Flexbox + `gap`
- [ ] Layout still readable when the browser window is narrowed (wrap allowed)

## Day 3 Homework

- Complete [Flexbox Froggy](https://flexboxfroggy.com/) (all levels if possible)
- Improve spacing consistency: pick one spacing scale (e.g. 0.5rem / 1rem / 1.5rem / 2rem) and stick to it
- Optional: style footer as a flex row (copyright left, “Back to top” link right)

## Day 3 Common Mistakes

- Putting `display: flex` on the wrong element (child instead of parent)  
- Using huge margins between items instead of `gap`  
- Forgetting `flex-wrap`, so content overflows on small screens  
- Fighting Flexbox with floats or absolute positioning  

---

# Day 4 — CSS Grid + Responsive Design + Finish

**Theme:** “Finish the look. Make it work on a phone.”

## Teach

| Topic | What to cover |
|-------|----------------|
| CSS Grid basics | `display: grid`, `grid-template-columns`, `gap` |
| When Grid vs Flex | Flex = one direction rows/columns of items; Grid = 2D page sections |
| Mobile-first idea | Style for phone first, then enhance with `min-width` media queries |
| Media queries | `@media (min-width: 768px) { ... }` |
| Simple polish | Hover states, consistent buttons, readable line length |
| Optional deploy | GitHub Pages or Netlify (stretch goal) |

## Do Together (25 min)

Projects gallery / skills grid:

```css
.projects-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

@media (min-width: 768px) {
  .projects-grid {
    grid-template-columns: 1fr 1fr;
  }
}

@media (min-width: 1024px) {
  .projects-grid {
    grid-template-columns: 1fr 1fr 1fr;
  }
}
```

Responsive nav tweak:

```css
@media (max-width: 600px) {
  .site-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.75rem;
  }
}
```

## Student Work (Day 4)

| Task | Details |
|------|---------|
| 1 | Convert one section (Projects cards or Skills) to CSS Grid |
| 2 | Add at least **one** media query for tablet/desktop |
| 3 | Test on phone width (DevTools device toolbar) |
| 4 | Final polish: hover states, spacing, colors consistent across pages |
| 5 | Update README with a short “Styles” note + screenshot optional |
| 6 | Commit: `Add Grid layout and responsive styles` |
| 7 | Push to GitHub |

## Day 4 Deliverable (Week 3 Mini Project Done)

**Styled Personal Website (v1)**

- [ ] Shared `styles.css` used on all pages
- [ ] Readable typography + consistent color theme
- [ ] Form and table styled
- [ ] Flexbox navbar
- [ ] At least one Grid section
- [ ] Works on mobile width (no horizontal scroll)
- [ ] Code pushed to GitHub

**Stretch:** Deploy with GitHub Pages / Netlify and paste the live URL in the README.

## Day 4 Homework

- Complete [Grid Garden](https://cssgridgarden.com/) (as many levels as possible)
- Lighthouse check: Accessibility + Best Practices — fix anything obvious
- Write 5 bullet points: “What CSS did I learn this week?”

---

## Mini Project Summary (End of Week 3)

**Name:** Styled Personal Website  

Take the Week 2 multi-page HTML site and ship a cohesive visual design.

| Requirement | Done? |
|-------------|-------|
| External `styles.css` on all pages | |
| Brand colors + typography | |
| Styled header/nav (Flexbox) | |
| Styled form + table | |
| Cards / section spacing (box model) | |
| Footer | |
| One Grid layout | |
| One responsive breakpoint | |
| GitHub updated | Create your own branch,(feature/my-site) push your changes in that new branch |

1. git pull
2. git checkout -b feature/my-site
3. Create 2 folders: /home and /my-work
4. Create two files in each of the folders, (/home) home.html, and styles.css, (my-site) my-site.html and styles.css
5. Link the files so that I can navigate through the pages on the site.
6/ git add .
9/ git commit -m "My first html site with css"
10. git push
- git push --set-upstream origin feature/my-site

---

## Week 3 Assessment Quiz

**Passing score:** 8/10 to advance to Week 4 (JavaScript)

1. What is the difference between HTML and CSS?
2. How do you link an external stylesheet?
3. Class selector vs ID selector — which should you use more often, and why?
4. In the box model, what is outside the border: margin or padding?
5. What does `box-sizing: border-box` do?
6. Name 3 Flexbox properties and what each controls.
7. When is CSS Grid a better choice than Flexbox?
8. Write a media query that applies styles from 768px width and up.
9. Why should you keep a visible `:focus` style on inputs and buttons?
10. **Practical:** Fix this so two boxes sit in a row with space between them:

```css
.row { }
.box { width: 45%; }
```

<details>
<summary><strong>Answer Key (Mentor Only)</strong></summary>

1. HTML structures content; CSS styles appearance/layout  
2. `<link rel="stylesheet" href="styles.css" />` in `<head>`  
3. Classes — reusable and lower specificity; IDs are unique and stronger  
4. Margin  
5. Width/height include padding and border, so sizing is more predictable  
6. Examples: `justify-content` (main axis), `align-items` (cross axis), `gap` (spacing), `flex-direction`, `flex-wrap`  
7. When you need a 2D layout (rows and columns together), e.g. galleries, page templates  
8. `@media (min-width: 768px) { /* styles */ }`  
9. Keyboard users need to see which control is active; removing outline without replacement hurts accessibility  
10. Example: `.row { display: flex; justify-content: space-between; gap: 1rem; }` (or Grid with 2 columns)

</details>

---

## Mentor Notes

### How to teach this week

- **Reuse Week 2 HTML** — don’t rebuild from scratch; styling existing pages is the win.
- **One layout idea per day:** Day 1 look → Day 2 spacing → Day 3 Flex → Day 4 Grid/responsive.
- Keep DevTools open the whole time; let the student change values live, then copy into CSS.
- If they get stuck fighting layout, ask: “Is the parent the flex/grid container?”

### Pace tips

| If student is… | Do this |
|----------------|---------|
| Moving fast | Add CSS variables for colors on Day 2; soft transitions on Day 4 |
| Struggling | Skip advanced Grid; use Flex-only layouts and one simple media query |
| Skipping mobile testing | Make Day 4 non-negotiable: resize to 375px width together |

### Stop / don’t advance if

- [ ] CSS is still only inline or only on one page  
- [ ] Student can’t explain margin vs padding  
- [ ] Navbar or cards were copied without understanding Flex parent/child  

---

## Resources

| Resource | Link |
|----------|------|
| MDN — Learn CSS | https://developer.mozilla.org/en-US/docs/Learn/CSS |
| web.dev — Learn CSS | https://web.dev/learn/css |
| Flexbox Froggy | https://flexboxfroggy.com/ |
| Grid Garden | https://cssgridgarden.com/ |
| CSS Diner (selectors) | https://flukeout.github.io/ |

---

## Week 3 Checklist

Before moving to Week 4 (JavaScript):

- [ ] Day 1–4 deliverables complete
- [ ] Mini project (styled multi-page site) done
- [ ] Quiz ≥ 80%
- [ ] Changes committed and pushed
- [ ] Optional live URL added to README

---

**Previous week:** [[Week-02-HTML5]]

**Next week:** Week 4 — JavaScript Fundamentals *(coming soon)*
