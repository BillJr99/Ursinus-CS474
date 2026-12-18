<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS474/gh-pages/_pages/Activities/liascript-frontend.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Front End Development with Bootstrap

Every affordance, signifier and accessibility decision from this course ends up as a line of HTML or CSS. Today we build a small page, from raw HTML to an accessible Bootstrap landing page.

**By the end of today you can:**

- Structure a page with semantic HTML and style it with CSS
- Build a responsive layout with flexbox, grid and Bootstrap
- Apply hierarchy, contrast, affordance and accessibility to a real page

<details><summary>Speaker notes</summary>

This is a hands-on class. Part of it is for our final projects, since many of you will build a front end. Do each part in order, and get it working before you move on.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Semantic structure | Compare two ways to write the same header |
| HTML | Read a well-structured page |
| CSS | Learn the box model |
| Layout | Use flexbox, grid and media queries |
| Bootstrap | Add a grid, components and utilities |
| Design and accessibility | Check your work against the course principles |
| Build | Make an accessible landing page |

**Do:** Join your team and choose a Presenter. Answer each question on your own first, then compare.

<details><summary>Speaker notes</summary>

Think alone, then compare. The Presenter reports where the team disagreed.

</details>

## Semantic Structure as an Affordance

Every web page has three layers. **HTML** gives structure and *meaning*, **CSS** gives presentation and **JavaScript** gives behavior. These two fragments can look identical:

`<div class="top"><div class="big">Adopt a Pet</div><div onclick="go()">Apply</div></div>`

`<header><h1>Adopt a Pet</h1><button type="button">Apply</button></header>`

**Discuss:** Both fragments can be styled to look identical. What does a screen reader user experience with each? What does the keyboard `Tab` key do with each?

**Discuss:** Relate this to Norman's affordances and signifiers: which element names act as signifiers, and to whom - the visual user, the assistive technology, or the next developer?

**Do:** Give two more examples of semantic HTML elements and what they "promise" about their content.

<details><summary>Speaker notes</summary>

If you have a screen reader handy, turn it on for a minute. The difference is hard to miss once you hear it.

</details>

## Part 1: HTML Structure

HTML describes *what things are*, not what they look like.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Campus Pet Adoption</title>
</head>
<body>
  <header>
    <nav><!-- site navigation --></nav>
  </header>
  <main>
    <h1>Find your new best friend</h1>
    <section aria-labelledby="pets-heading">
      <h2 id="pets-heading">Available pets</h2>
      <!-- content -->
    </section>
  </main>
  <footer>&copy; 2024 Campus Pet Adoption</footer>
</body>
</html>
```

- **Use semantic elements** (`header`, `nav`, `main`, `section`, `article`, `footer`, `button`, `label`) instead of a page of `div`s. Assistive technologies, search engines and keyboards all rely on the names.
- **Use one `h1` per page**, and nest heading levels without skipping. Screen reader users move by headings the way sighted users skim.
- **Give every image `alt` text** that says what it does, or `alt=""` if it is only decoration.
- **Include the `viewport` meta tag.** Without it, phones show a zoomed-out desktop page.

**Do:** Type the page into a file named `index.html` and open it in a browser.

<details><summary>Speaker notes</summary>

Read the code top to bottom with them. Point out that the structure says what each part is, before any styling is added.

</details>

## Part 2: CSS and the Box Model

Every element is a box: **content**, wrapped in **padding**, wrapped in a **border**, wrapped in **margin**. Most alignment frustration is a box model misunderstanding.

```css
* { box-sizing: border-box; }  /* width now includes padding and border */

.card {
  padding: 1rem;         /* space inside the border */
  border: 1px solid #ccc;
  margin: 1rem 0;        /* space outside the border */
}
```

- `box-sizing: border-box` makes `width: 300px` mean the *visible* width, padding and border included.
- Vertical margins between elements *collapse*: they overlap instead of adding. When spacing looks wrong, hover the element in the browser's developer tools and read the box model diagram.
- Use relative units (`rem` for sizes, `%` for widths) instead of pixels where you can. They respect the user's font-size setting, which is an accessibility feature.

**Do:** Open developer tools (F12), hover an element and find its padding and margin.

<details><summary>Speaker notes</summary>

Developer tools are the most useful thing you will learn today. Keep them open from now on.

</details>

## Part 3: Flexbox, Grid and Media Queries

**Flexbox** lays items out in *one dimension* (a row or a column). It is good for navigation bars, toolbars and centering.

```css
.toolbar {
  display: flex;
  justify-content: space-between;  /* main axis */
  align-items: center;             /* cross axis */
  gap: 1rem;
}
```

**CSS Grid** lays items out in *two dimensions*, such as page shells and card galleries.

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 1rem;
}
```

That `gallery` rule is fully responsive with no media query: the browser fits as many 240px-minimum columns as the screen allows. When you need different rules at different sizes, use a media query:

```css
@media (max-width: 768px) {
  .sidebar { display: none; }
}
```

Design mobile-first. Write base styles for small screens, then add `min-width` queries for larger ones. Constraints come first and enhancements second, the same discipline we saw with constrained applications.

**Discuss:** Resize any Bootstrap-based site (try the [Bootstrap Examples gallery](https://getbootstrap.com/docs/5.3/examples/)) from desktop down to phone width, using developer tools (F12, then device emulation). Identify three things that change as the viewport narrows (navigation, columns, image sizes, spacing). At roughly what widths do they change?

**Discuss:** Why do frameworks define standard "breakpoints" instead of letting every developer pick their own?

**Discuss:** Who benefits from a mobile-first design process besides phone users? Consider low-vision users who zoom to 400%.

<details><summary>Speaker notes</summary>

Do not memorize the properties. Learn to say which tool you need: one dimension is flexbox, two dimensions is grid. Then look up the syntax.

</details>

## Part 4: Bootstrap

[Bootstrap](https://getbootstrap.com/) packages these layout tools and a library of tested components behind consistent class names. You get a responsive grid and components whose keyboard and screen reader behavior is already built. Add it with two lines (from the [introduction docs](https://getbootstrap.com/docs/5.3/getting-started/introduction/)):

```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
```

**Do:** Add both lines to the skeleton from Part 1 and reload.

<details><summary>Speaker notes</summary>

You will see the page change even though you wrote no CSS. That is the first sign it works.

</details>

## The Bootstrap Grid

The grid has 12 columns. You choose how many each element spans *at each breakpoint*: `sm` 576px and up, `md` 768px, `lg` 992px, `xl` 1200px.

```html
<div class="container">
  <div class="row">
    <div class="col-12 col-md-8">Main content</div>
    <div class="col-12 col-md-4">Sidebar</div>
  </div>
</div>
```

Read `col-12 col-md-8` as: "full width on phones, and 8 of 12 columns from the `md` breakpoint up." The sidebar stacks below the content on phones and sits beside it on larger screens, with no CSS written.

**Do:** Change `col-md-8` and `col-md-4` to `col-md-6` and `col-md-6`, then resize the window.

<details><summary>Speaker notes</summary>

Have teams predict what will happen before they resize. The numbers in one row should add to twelve.

</details>

## Components and Utilities

Each component links to documentation with examples you can copy.

- **[Navbar](https://getbootstrap.com/docs/5.3/components/navbar/)** is a responsive header that collapses into a "hamburger" on small screens.
- **[Cards](https://getbootstrap.com/docs/5.3/components/card/)** hold a pet, a product or a post: image, title, text and action.
- **[Forms](https://getbootstrap.com/docs/5.3/forms/overview/)** are styled inputs. Every example pairs an `<input>` with a `<label for=...>`, which is an accessibility requirement and not decoration.
- **[Buttons](https://getbootstrap.com/docs/5.3/components/buttons/)** use `btn btn-primary` for the main action and `btn-outline-secondary` for lesser ones. The visual weight *is* the hierarchy signal.
- **[Modals](https://getbootstrap.com/docs/5.3/components/modal/)** trap keyboard focus correctly, which is hard by hand. They interrupt the user, so use them sparingly.
- **[Alerts](https://getbootstrap.com/docs/5.3/components/alerts/)** give feedback. Remember Norman: every action deserves timely feedback.

**Utility classes** replace one-off CSS: spacing (`mt-3`, `p-4`, `gap-2`), layout (`d-flex`, `justify-content-between`, `align-items-center`), text (`text-center`, `fw-bold`, `text-muted`) and color (`bg-light`, `text-danger`). This is a centered, spaced toolbar with no custom stylesheet:

```html
<div class="d-flex justify-content-between align-items-center p-3 bg-light">
  <span class="fw-bold">Campus Pet Adoption</span>
  <button class="btn btn-primary">Apply to Adopt</button>
</div>
```

Color utilities such as `text-danger` carry meaning *only* for people who can see that color. Pair color with text or an icon ("Error: ..." instead of red text alone).

**Do:** Build the toolbar above and change its colors with two utility classes.

<details><summary>Speaker notes</summary>

Treat the component list as a menu. Use the documentation and copy the examples, then change the words.

</details>

## Part 5: Applying Course Concepts

A framework gives you components. It cannot give you a *design*. This is where the rest of the course comes in.

| Principle | Front-end application |
|---|---|
| Visual hierarchy | One `h1`. Heading sizes descend with importance. The primary action is the largest, highest-contrast button |
| Contrast | Text meets WCAG AA (4.5:1 normal text, 3:1 large text). Check with the [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) |
| Affordance and signifiers | Links look like links and buttons look like buttons. Interactive elements have hover, focus and active states. Never remove focus outlines without replacing them |
| Consistency (Jakob's Law) | Navigation at the top, the logo links home, destructive actions ask for confirmation |
| Feedback | A form shows success or specific, polite error messages next to the field |
| Constraint | Disable or hide actions that are not valid. Use `input type="date"` instead of free text where you can |

**Discuss:** Which row of this table is the hardest to get right on your own project?

**Do:** Check one row of the table against a page you built or use often.

<details><summary>Speaker notes</summary>

Each row is something we already studied. Name the class where each came from.

</details>

## Accessibility in the Front End

Semantic HTML does most of the work. The rest is deliberate:

1. **Keyboard access:** every interactive element is reachable and works with `Tab`, `Enter` and `Space`, in a sensible order. Test by unplugging your mouse.
2. **Labels:** every form control has a `<label>`, and icon-only buttons get `aria-label="..."`.
3. **ARIA, sparingly:** the [first rule of ARIA](https://www.w3.org/TR/using-aria/#rule1) is to prefer a native HTML element over adding roles to a `div`. Use ARIA for real gaps (`aria-expanded` on a custom disclosure, `role="alert"` for status messages).
4. **Do not rely on color alone,** and honor `prefers-reduced-motion` for animation.
5. **Audit it:** run the [WAVE tool](https://wave.webaim.org/) on every page you build. Zero errors is the floor, not the ceiling.

**Do:** Put your mouse aside and operate the page you built using only the keyboard.

<details><summary>Speaker notes</summary>

Do the keyboard test before WAVE. It finds problems the tool cannot see.

</details>

## Try It: Build an Accessible Landing Page

Build a one-page site for a fictional service (a campus pet adoption center, a study-group finder, a food pantry) or a mock landing page for your final project. Work in a plain `index.html` file, or start from the [Bootstrap examples](https://getbootstrap.com/docs/5.3/examples/) gallery. Get each step working before the next.

1. **Skeleton (HTML only).** Use semantic structure: a `header` with `nav`, a `main` with an `h1` hero, a features `section` of cards, a signup `form` in its own `section` and a `footer`. Check that the headings nest.
2. **Bootstrap layout.** Add the CDN links. Put the hero in a `container` with a `row`. Make three feature cards that stack on phones and sit three across on desktop (`col-12 col-md-4`).
3. **Navbar and form.** Add a collapsing navbar and a signup form (name, email, one `select`) with `label`s and a clear `btn btn-primary` submit button.
4. **Design pass.** Check the hierarchy, verify contrast with the WebAIM checker and confirm that hover and focus states are visible.
5. **Accessibility pass.** Go through the checklist on the next slide, then run WAVE and fix every error.
6. **Stretch goals (optional).** Add a modal ("Adoption application received!") triggered by the form, add a `prefers-color-scheme` dark mode, or replace the card gallery with the `auto-fill` grid from Part 3.

<details><summary>Speaker notes</summary>

Steps one through five are the work for today. The stretch goals are optional, and doing them is not needed for credit.

</details>

## Accessibility Checklist

Adapted from WCAG via WebAIM.

- [ ] Page has a descriptive `<title>` and a `lang` attribute
- [ ] Exactly one `h1`, and heading levels do not skip
- [ ] All images have appropriate `alt` text
- [ ] All form inputs have associated `<label>`s
- [ ] All text meets AA contrast (4.5:1, or 3:1 for large text)
- [ ] Every feature works with the keyboard only, and focus is always visible
- [ ] Color is never the only carrier of meaning
- [ ] The page is readable and usable at 200% zoom and at phone width
- [ ] WAVE reports zero errors

**Do:** Trade laptops with a neighbor and complete each other's checklists. It is a two-person heuristic evaluation, like the stakeholder testing you will document in your final project design report.

<details><summary>Speaker notes</summary>

Reviewing a stranger's work is easier than checking your own. Do the swap, then fix what your neighbor found.

</details>

## Explore Further

- [MDN - Structuring content with HTML](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)
- [MDN - CSS styling basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics)
- [Bootstrap 5.3 Documentation - Introduction](https://getbootstrap.com/docs/5.3/getting-started/introduction/)
- [CSS-Tricks - A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [CSS-Tricks - A Complete Guide to CSS Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [WebAIM - WCAG 2 Overview](https://webaim.org/standards/wcag/)

<details><summary>Speaker notes</summary>

The two CSS-Tricks guides are the ones to bookmark. You will go back to them often.

</details>
