
# The Cascade – CSS Foundations

## 1. The Cascade
The cascade determines which CSS rules are applied to HTML elements.

Unexpected CSS behaviour can happen because of:
- Browser default styles.
- Not understanding how a CSS property works.
- Not understanding the cascade.

## 2. Origin
Browsers provide default styles for HTML elements.

Our custom CSS takes priority over browser default CSS.

## 3. Specificity
When multiple CSS rules target the same element, more specific declarations take precedence.

Priority:
1. ID selectors
2. Class selectors
3. Type selectors

Inline styles have the highest specificity compared to selectors.

### Example 1 – Class specificity
`.main .list` wins over `.subsection` because it has more class selectors.

### Example 2 – ID specificity
`#subsection` wins over `.main .list` because an ID is more specific than classes.

### Example 3 – Comparing selector types
`.main #subsection` wins over `#subsection` because both have one ID, but the first also has a class.

## 4. Not Everything Adds to Specificity

- Universal selector (`*`) has no specificity value.
- Combinators do not add specificity.
- Chaining and descendant selectors can have equal specificity when they contain the same number and type of selectors.
- A type selector has higher specificity than the universal selector.

## 5. Rule Order
When conflicting rules have equal specificity, the last defined rule wins.

Example:
- `.alert` sets red.
- `.warning` sets yellow.
- `.warning` wins when both classes apply to the same element.

## 6. Inheritance
Certain CSS properties are inherited from parent elements when no value is directly applied to the child.

Examples of usually inherited properties:
- color
- font-size
- font-family

A child with its own directly applied color uses that color.
A child without its own color inherits its parent's color.

## 7. Practice Record

- [x] Origin and specificity examples
- [x] Universal selector example
- [x] Rule order example
- [x] Inheritance example
- [ ] Interactive CSS Cascade article
- [ ] 01-cascade-fix exercise

## 8. Key Learning
Understanding origin, specificity, rule order and inheritance helps determine which CSS declarations are applied to HTML elements.
