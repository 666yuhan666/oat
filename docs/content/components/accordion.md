+++
title = "Accordion"
weight = 20
description = "Collapsible sections using native <details> and <summary> elements. No JS required."
+++

Use native `<details>` and `<summary>` for collapsible content. The accordion component is built on standard HTML elements, providing accessibility and keyboard navigation out of the box.

---

## Expected Behavior

### Mouse Click

| Action | Expected Behavior |
|--------|-------------------|
| **Hover** | Summary background changes to `var(--muted)` for visual feedback |
| **Click anywhere on summary** | Toggles expand/collapse state (entire row is clickable) |
| **Click text area** | Toggles expand/collapse state |
| **Click icon area** | Toggles expand/collapse state |
| **Click padding area** | Toggles expand/collapse state (min-height: 48px ensures large touch target) |

**Visual Feedback:**
- Arrow icon rotates 180° when expanded
- Border appears below summary when expanded
- Slight press animation (1px translate) on click

---

### Mobile Touch

| Action | Expected Behavior |
|--------|-------------------|
| **Tap anywhere on summary** | Toggles expand/collapse state |
| **Double tap** | Does not zoom page (`touch-action: manipulation`) |
| **Tap highlight** | No semi-transparent overlay (`-webkit-tap-highlight-color: transparent`) |

**Touch Target Optimization:**
- Minimum height: 48px (meets WCAG 2.1 guidelines for touch targets)
- Entire summary row is interactive
- No browser gesture delays

---

### Keyboard Navigation

| Key | Expected Behavior |
|-----|-------------------|
| **Tab** | Moves focus to the next accordion summary |
| **Shift + Tab** | Moves focus to the previous accordion summary |
| **Enter** | Toggles expand/collapse of the focused accordion |
| **Space** | Toggles expand/collapse of the focused accordion |

**Focus Visual Feedback:**
- 2px solid outline using `var(--ring)` color
- Outline offset: -2px (inside the element)
- Background color changes to `var(--muted)`
- Focus styles only appear when using keyboard (`:focus-visible`)

---

## Visual States

| State | Visual Appearance |
|-------|-------------------|
| **Default** | Standard styling with border |
| **Hover** | Background: `var(--muted)` |
| **Active** | 1px translate (press animation) |
| **Focus-visible** | 2px outline + `var(--muted)` background |
| **Expanded (`[open]`)** | Border below summary, arrow rotated 180° |
| **Disabled (`[disabled]`)** | 50% opacity, `not-allowed` cursor |

---

## Usage Examples

### Basic Accordion

```html
<details>
  <summary>What is Oat</summary>
  <p>Oat is a minimal, semantic-first UI component library with zero dependencies.</p>
</details>
```

### Default Open

Add the `open` attribute to have an accordion expanded by default:

```html
<details open>
  <summary>Default Open</summary>
  <p>This accordion is expanded when the page loads.</p>
</details>
```

### Long Content

Accordions can contain any type of content, including long text, lists, and code blocks:

```html
<details>
  <summary>Complete Usage Guide</summary>
  <h4>Step 1: Include the CSS</h4>
  <pre><code>&lt;link rel="stylesheet" href="oat.min.css"&gt;</code></pre>
  
  <h4>Step 2: Include the JavaScript (optional)</h4>
  <pre><code>&lt;script src="oat.min.js"&gt;&lt;/script&gt;</code></pre>
  
  <h4>Step 3: Write Semantic HTML</h4>
  <p>Use standard HTML elements like <code>&lt;details&gt;</code>, <code>&lt;summary&gt;</code>, <code>&lt;button&gt;</code>, etc. Oat styles them automatically.</p>
  
  <h4>Key Benefits</h4>
  <ul>
    <li>No build tools required</li>
    <li>Zero dependencies</li>
    <li>Semantic HTML first</li>
    <li>Full keyboard accessibility</li>
    <li>Mobile-optimized touch targets</li>
  </ul>
</details>
```

### Grouped Accordions

Use the `name` attribute to group accordions like radio buttons (only one can be open at a time):

```html
<details name="group">
  <summary>Option A</summary>
  <p>Content for option A. Opening this will close Option B.</p>
</details>

<details name="group">
  <summary>Option B</summary>
  <p>Content for option B. Opening this will close Option A.</p>
</details>
```

### Multiple Accordions (Stacked)

Multiple accordions without the `name` attribute can all be open simultaneously:

```html
<details>
  <summary>Section 1: Introduction</summary>
  <p>This section can be open while others are also open.</p>
</details>

<details>
  <summary>Section 2: Features</summary>
  <p>Each accordion operates independently.</p>
</details>

<details>
  <summary>Section 3: Usage</summary>
  <p>Users can open multiple sections for comparison.</p>
</details>
```

### Disabled State

Use the `disabled` attribute to create non-interactive accordions:

```html
<details disabled>
  <summary>Coming Soon (Disabled)</summary>
  <p>This feature is not yet available.</p>
</details>
```

**Note:** Browser support for `disabled` on `<details>` varies. The CSS provides visual feedback regardless.

---

## Complete Demo Set

Here's a comprehensive set of examples covering all common scenarios:

{% demo() %}
```html
<h3>Basic Examples</h3>

<details>
  <summary>What is Oat UI?</summary>
  <p>Oat is an ultra-lightweight HTML + CSS, semantic UI component library with zero dependencies. No framework, build, or dev complexity. Just include the tiny CSS and JS files.</p>
</details>

<details open>
  <summary>Why use semantic HTML?</summary>
  <p>Semantic HTML provides accessibility out of the box. Screen readers understand <code>&lt;details&gt;</code> and <code>&lt;summary&gt;</code> natively, and keyboard navigation works without any JavaScript.</p>
  <p>Benefits:</p>
  <ul>
    <li>Better SEO (search engines understand semantic structure)</li>
    <li>Improved accessibility (screen reader support)</li>
    <li>Cleaner, more maintainable code</li>
    <li>Future-proof (follows web standards)</li>
  </ul>
</details>

<hr>

<h3>Long Content Example</h3>

<details>
  <summary>Complete Installation Guide</summary>
  
  <h4>Method 1: Direct Download</h4>
  <ol>
    <li>Download <code>oat.min.css</code> and <code>oat.min.js</code></li>
    <li>Place them in your project's assets folder</li>
    <li>Include them in your HTML:</li>
  </ol>
  
  <pre><code>&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
  &lt;link rel="stylesheet" href="path/to/oat.min.css"&gt;
&lt;/head&gt;
&lt;body&gt;
  &lt;!-- Your content here --&gt;
  &lt;script src="path/to/oat.min.js"&gt;&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

  <h4>Method 2: CDN (Recommended)</h4>
  <pre><code>&lt;link rel="stylesheet" href="https://unpkg.com/@knadh/oat/oat.min.css"&gt;
&lt;script src="https://unpkg.com/@knadh/oat/oat.min.js"&gt;&lt;/script&gt;</code></pre>

  <h4>Method 3: npm</h4>
  <pre><code>npm install @knadh/oat</code></pre>

  <h4>Verifying Installation</h4>
  <p>After including the files, test with a simple button:</p>
  <pre><code>&lt;button&gt;Test Button&lt;/button&gt;</code></pre>
  <p>If the button has Oat's styling, the installation was successful!</p>
</details>

<hr>

<h3>Grouped Accordions (Radio-like Behavior)</h3>

<p><em>Only one can be open at a time when using the same <code>name</code> attribute:</em></p>

<details name="plan">
  <summary>🆓 Free Plan</summary>
  <ul>
    <li>Up to 5 projects</li>
    <li>1GB storage</li>
    <li>Community support</li>
  </ul>
  <p><strong>Price: $0/month</strong></p>
</details>

<details name="plan">
  <summary>⭐ Pro Plan</summary>
  <ul>
    <li>Unlimited projects</li>
    <li>100GB storage</li>
    <li>Priority support</li>
    <li>Advanced features</li>
  </ul>
  <p><strong>Price: $19/month</strong></p>
</details>

<details name="plan">
  <summary>🏢 Enterprise Plan</summary>
  <ul>
    <li>Everything in Pro</li>
    <li>Custom integrations</li>
    <li>Dedicated support</li>
    <li>SLA guarantee</li>
  </ul>
  <p><strong>Price: Contact sales</strong></p>
</details>

<hr>

<h3>Multiple Independent Accordions</h3>

<p><em>All can be open simultaneously for easy comparison:</em></p>

<details>
  <summary>📦 Package Size Comparison</summary>
  <table>
    <thead>
      <tr>
        <th>Library</th>
        <th>CSS Size</th>
        <th>JS Size</th>
        <th>Total (min+gz)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Oat UI</strong></td>
        <td>~32KB</td>
        <td>~6KB</td>
        <td><strong>~8KB</strong></td>
      </tr>
      <tr>
        <td>Bootstrap</td>
        <td>~150KB</td>
        <td>~60KB</td>
        <td>~60KB</td>
      </tr>
      <tr>
        <td>Tailwind</td>
        <td>Varies*</td>
        <td>0KB</td>
        <td>Varies*</td>
      </tr>
    </tbody>
  </table>
  <p><em>* Depends on configuration and purging</em></p>
</details>

<details>
  <summary>🎨 Feature Comparison</summary>
  <table>
    <thead>
      <tr>
        <th>Feature</th>
        <th>Oat UI</th>
        <th>Traditional Libraries</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Zero dependencies</td>
        <td>✅</td>
        <td>❌</td>
      </tr>
      <tr>
        <td>Semantic HTML first</td>
        <td>✅</td>
        <td>⚠️ Class-based</td>
      </tr>
      <tr>
        <td>No build required</td>
        <td>✅</td>
        <td>⚠️ Often required</td>
      </tr>
      <tr>
        <td>Native accessibility</td>
        <td>✅</td>
        <td>⚠️ ARIA required</td>
      </tr>
      <tr>
        <td>Keyboard navigation</td>
        <td>✅ (native)</td>
        <td>⚠️ JS required</td>
      </tr>
    </tbody>
  </table>
</details>

<details>
  <summary>🛠️ Use Cases</summary>
  <h4>Perfect for:</h4>
  <ul>
    <li><strong>Documentation sites</strong> - FAQ sections, collapsible docs</li>
    <li><strong>Product pages</strong> - Feature descriptions, pricing tables</li>
    <li><strong>Admin panels</strong> - Settings sections, navigation menus</li>
    <li><strong>Blog posts</strong> - Expandable code blocks, additional info</li>
    <li><strong>Mobile apps</strong> - Optimized touch targets, small footprint</li>
  </ul>
  
  <h4>When to consider alternatives:</h4>
  <ul>
    <li>Need complex nested accordions with JS behavior</li>
    <li>Require drag-and-drop reordering</li>
    <li>Need animated transitions beyond what CSS provides</li>
  </ul>
</details>

<hr>

<h3>Keyboard Accessibility Test</h3>

<p><em>Use Tab to navigate, Enter/Space to toggle:</em></p>

<details>
  <summary>Test 1: Focus with Tab</summary>
  <p>Press <strong>Tab</strong> until this summary is focused. You should see:</p>
  <ul>
    <li>A 2px outline around the summary</li>
    <li>Background color change to muted</li>
  </ul>
  <p>Then press <strong>Enter</strong> or <strong>Space</strong> to toggle.</p>
</details>

<details>
  <summary>Test 2: Navigate with Shift+Tab</summary>
  <p>Press <strong>Shift + Tab</strong> to go back to the previous accordion.</p>
  <p>This tests reverse navigation through interactive elements.</p>
</details>

<details>
  <summary>Test 3: Multiple toggles</summary>
  <p>Focus this accordion, then:</p>
  <ol>
    <li>Press Enter to expand</li>
    <li>Press Enter again to collapse</li>
    <li>Press Space to expand</li>
    <li>Press Space again to collapse</li>
  </ol>
  <p>Both keys should work identically for toggling.</p>
</details>
```
{% end %}

---

## Accessibility Checklist

✅ **WCAG 2.1 Compliance:**

| Criterion | Status | Notes |
|-----------|--------|-------|
| 2.1.1 Keyboard (Level A) | ✅ | Full keyboard support via native HTML |
| 2.4.7 Focus Visible (Level AA) | ✅ | Clear focus styles via `:focus-visible` |
| 2.5.5 Target Size (Level AA) | ✅ | Minimum 48px touch target height |
| 3.2.1 On Focus (Level A) | ✅ | No unexpected behavior on focus |
| 4.1.2 Name, Role, Value (Level A) | ✅ | Native semantics provide proper role |

---

## Browser Support

The accordion component relies on native `<details>` and `<summary>` elements:

| Browser | Support | Notes |
|---------|---------|-------|
| Chrome | ✅ | Full support |
| Firefox | ✅ | Full support |
| Safari | ✅ | Full support (14.1+) |
| Edge | ✅ | Full support |

**Progressive Enhancement:**
- Browsers without `<details>` support will show all content expanded
- The CSS still provides styling for the content
- Consider adding a polyfill if supporting very old browsers
