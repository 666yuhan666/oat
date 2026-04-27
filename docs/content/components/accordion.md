+++
title = "Accordion"
weight = 20
description = "Collapsible sections using native <details> and <summary> elements. No JS required."
+++

Use native `<details>` and `<summary>` for collapsible content.

## Keyboard Accessibility

The accordion component fully supports keyboard navigation:

- **Tab**: Navigate to the next accordion summary
- **Shift + Tab**: Navigate to the previous accordion summary
- **Enter**: Toggle expand/collapse the focused accordion
- **Space**: Toggle expand/collapse the focused accordion

## Visual States

- **Focus-visible**: When focused via keyboard, the summary shows a highlight outline and background
- **Hover**: Hovering with mouse shows a subtle background change
- **Active**: Click/press state shows a slight press animation
- **Disabled**: Semi-transparent appearance, non-interactive

{% demo() %}
```html
<details>
  <summary>What is Oat</summary>
  <p>Oat is a minimal, semantic-first UI component library with zero dependencies.</p>
</details>

<details>
  <summary>How do I use it</summary>
  <p>Include the CSS and JS files, then write semantic HTML. Most elements are styled by default.</p>
</details>

<details open>
  <summary>Default Open</summary>
  <p>Add the <code>open</code> attribute to have an accordion expanded by default.</p>
</details>

<details>
  <summary>Is it accessible</summary>
  <p>Yes! It uses semantic HTML and ARIA attributes. Keyboard navigation works out of the box.</p>
  <ul>
    <li>Tab to focus the summary</li>
    <li>Press Enter or Space to toggle</li>
    <li>Clear visual feedback for all interaction states</li>
  </ul>
</details>

<details name="same">
  <summary>This is grouped with the next one</summary>
  <p>Using the <code>name</code> attribute groups items like radio.</p>
</details>

<details name="same">
  <summary>This is grouped with the previous one</summary>
  <p>Using the <code>name</code> attribute groups items like radio.</p>
</details>
```
{% end %}
