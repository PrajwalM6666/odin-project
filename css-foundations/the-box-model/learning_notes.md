# CSS Foundations — The Box Model

## 1. What Is the CSS Box Model?

Every HTML element is represented as a rectangular box in CSS.

The CSS box model consists of four parts:

1. **Content** – The actual text, image, or other content inside the element.
2. **Padding** – Space between the content and the border.
3. **Border** – The line surrounding the padding and content.
4. **Margin** – Space outside the border, separating the element from other elements.

### Remember the order

Content → Padding → Border → Margin

### Example

```css
.box {
  width: 300px;
  padding: 20px;
  border: 5px solid black;
  margin: 10px;
}
```

The content width is 300px.

The total width occupied by the element, including padding and border, is:

300 + 20 + 20 + 5 + 5 = 350px.

Including the left and right margins, the total horizontal space occupied is 370px.

---

## 2. Block and Inline Boxes

CSS elements can behave differently depending on their display type.

### Block-level elements

- Start on a new line.
- Take up the available width by default.
- Width and height can be set.
- Margin and padding can be applied on all four sides.

Examples: `div`, `p`, `h1`, `section`.

### Inline elements

- Do not start on a new line.
- Stay within the flow of surrounding text.
- Take up only the space required by their content.
- Width and height do not normally affect inline elements.
- Horizontal margins and padding work normally.
- Vertical padding and borders can overlap surrounding lines.
- Vertical margins do not push surrounding lines apart in the same way as block elements.

Example: `span`, `a`, `strong`.

### Example

```html
<p>
  I am a paragraph. Some of the
  <span>words</span> have been wrapped in a span element.
</p>
```

The `span` stays within the paragraph instead of starting a new line.

---

## 3. Inner and Outer Display Types

The CSS `display` property controls how an element behaves.

It has two important aspects:

### Outer display type

Controls how the element behaves in relation to other elements.

Examples:

- `block`
- `inline`

### Inner display type

Controls how the content inside an element is laid out.

Examples:

- `flow`
- `flex`
- `grid`

For example:

```css
.container {
  display: flex;
}
```

The container behaves as a block-level element by default, while its children are arranged using flexbox.

### Common display types

- `block` – Starts on a new line and takes available width.
- `inline` – Flows within surrounding text.
- `inline-block` – Flows like inline content but supports width and height.
- `flex` – Arranges children using Flexbox.
- `inline-flex` – Behaves like inline content outside, with Flexbox layout inside.
- `grid` – Arranges children using CSS Grid.
- `none` – Removes the element from the layout.

---

## 4. The Standard Box Model

The default CSS box model uses:

```css
box-sizing: content-box;
```

In this model:

- `width` controls only the content width.
- `height` controls only the content height.
- Padding and border are added outside the specified width and height.

### Example

```css
.box {
  width: 300px;
  padding: 20px;
  border: 5px solid black;
  box-sizing: content-box;
}
```

Total width:

300 + 40 + 10 = 350px.

The actual width is 350px, not 300px.

---

## 5. The Alternative Box Model

The alternative box model uses:

```css
box-sizing: border-box;
```

In this model:

- The specified width includes content, padding, and border.
- The specified height includes content, padding, and border.
- Padding and border are included within the specified dimensions.

### Example

```css
.box {
  width: 300px;
  padding: 20px;
  border: 5px solid black;
  box-sizing: border-box;
}
```

The total width remains 300px.

Content width:

300 - 40 - 10 = 250px.

### Applying border-box globally

A common practice is:

```css
* {
  box-sizing: border-box;
}
```

This applies `border-box` to all elements.

It makes sizing easier because padding and borders do not increase the specified width and height.

---

## 6. Margins, Padding and Borders

### Margin

- Margin is the space outside an element's border.
- It separates elements from one another.
- It can use lengths, percentages, and `auto`.
- Negative margin values are also allowed.

Example:

```css
.box {
  margin: 20px;
}
```

### Padding

- Padding is the space inside the border.
- It creates space between the content and the border.
- It can be applied to all four sides.

Example:

```css
.box {
  padding: 20px;
}
```

### Border

- Border surrounds the content and padding.
- It can have width, style, and colour.

Example:

```css
.box {
  border: 2px solid black;
}
```

---

## 7. Margin Shorthand

CSS allows us to set margins using one to four values.

### One value

```css
.box {
  margin: 20px;
}
```

Applies 20px to all four sides.

### Two values

```css
.box {
  margin: 10px 20px;
}
```

- Top and bottom: 10px.
- Left and right: 20px.

### Three values

```css
.box {
  margin: 10px 20px 30px;
}
```

- Top: 10px.
- Left and right: 20px.
- Bottom: 30px.

### Four values

```css
.box {
  margin: 10px 20px 30px 40px;
}
```

The order is:

Top → Right → Bottom → Left.

Remember: **TRBL**.

---

## 8. Individual Margin Properties

Instead of shorthand, each side can be controlled separately.

```css
.box {
  margin-top: 10px;
  margin-right: 20px;
  margin-bottom: 30px;
  margin-left: 40px;
}
```

These properties control the margin on each individual side.

---

## 9. Auto Margins and Centering

The `auto` value can be used to centre an element horizontally.

Example:

```css
.container {
  width: 980px;
  margin: 0 auto;
}
```

Explanation:

- `width: 980px` gives the container a specified width.
- `margin: 0 auto` sets top and bottom margins to zero.
- Left and right margins automatically share the available space.

This centres the container horizontally.

Important points:

- A specified width is needed for this common centering technique.
- Without a specified width, a normal block element generally fills the available width, so horizontal auto margins do not produce the same centering effect.
- `margin-top: auto` and `margin-bottom: auto` do not normally centre a block element vertically.

---

## 10. Collapsing Margins

Vertical margins of block-level elements can sometimes collapse.

This means that when two vertical margins meet, they combine into one margin instead of being added together.

The resulting margin is generally equal to the larger of the two positive margins.

### Example

```html
<h2>Collapsing Margins</h2>
<p>Example text.</p>
```

```css
h2 {
  margin-bottom: 20px;
}

p {
  margin-top: 10px;
}
```

The gap between the heading and paragraph is 20px, not 30px.

Why?

The two vertical margins collapse. The larger margin wins.

### Important points

- Vertical margins can collapse.
- Horizontal margins do not collapse.
- Margins can collapse between adjacent elements.
- Margins can also collapse between a parent and its nested child in certain circumstances.

### Benefits of margin collapsing

1. Prevents empty elements from creating unnecessary vertical space.
2. Helps maintain consistent spacing between headings and paragraphs without resetting every margin.
3. Can also apply to nested elements.

### Nested margin example

Suppose:

- Parent `div` has a top margin of 40px.
- Nested paragraph has a top margin of 30px.

The margins may collapse to 40px instead of adding up to 70px.

The larger margin is used.

---

## 11. Negative Margins

A positive margin pushes elements away by creating space.

A negative margin reduces space and can pull the element itself or nearby elements toward it.

### Example 1: Pulling a heading outward

A container has padding. A heading inside it has negative left and right margins.

```css
h2 {
  margin-left: -20px;
  margin-right: -20px;
}
```

What happens?

- The heading moves 20px to the left.
- It extends 20px further to the right.
- It can extend through the container's padding towards its edges.

### Example 2: Pulling the next paragraph upward

```css
p:first-child {
  margin-bottom: -20px;
}
```

What happens?

- The first paragraph gets a negative bottom margin.
- The space below it is reduced.
- The next paragraph moves upward, closer to the first paragraph.

### Remember

- Negative left margin pulls the element left.
- Negative right margin pulls the element right.
- Negative bottom margin reduces the space below the element and can pull following content upward.

---

## 12. Related Property: Padding

Padding is closely related to margin, but they are different.

| Margin | Padding |
|---|---|
| Space outside the border | Space inside the border |
| Separates elements | Separates content from the border |
| Can be negative | Cannot be negative |

Example:

```css
.box {
  margin: 20px