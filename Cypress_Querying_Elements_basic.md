# Cypress Quering Elements (basic)

You can query element by get() API

```javascript
cy.get('input.post-title')
    .type('My First Post')
```

## Supported Selectors
`Cypress` supports any `jQuery` element selectors. That includes most of the [CSS selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors) and non standard selectors.

[[Complete `jQuery` selectors reference]](https://api.jquery.com/category/selectors/)

[[Complete `CSS3` selectors reference](https://www.w3.org/TR/selectors-3)]

## Looking in to jQuery selectors
To use any meta characters (such as  ``!"#$%&'()*+,./:;<=>?@[\]^\`{|}~``) as a literal part of name, it must be escaped with `\\`