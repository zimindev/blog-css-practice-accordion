# CSS Practice: An FAQ Accordion with details and summary 📂

![CSS Practice: An FAQ Accordion with details and summary](cover.png)

> An FAQ accordion without JavaScript: details and summary, one open item at a time, your own icon and a smooth opening.

📖 Read on the blog: [blog.zimin.dev/css-practice-accordion-with-details-and-summary](https://blog.zimin.dev/css-practice-accordion-with-details-and-summary/)

▶️ Live demo: [zimindev.github.io/blog-css-practice-accordion](https://zimindev.github.io/blog-css-practice-accordion/)

Hi, friends! An FAQ section is on almost every site. HTML already has a ready accordion that works from the keyboard and can be found with page search in many browsers. We only need to style it.

## HTML

The same `name` on all items means only one can be open. Remove it if several should stay open.

```html
<div class="faq">
  <details class="faq__item" name="faq" open>
    <summary>How long does delivery take?</summary>
    <p>Usually two or three days.</p>
  </details>

  <details class="faq__item" name="faq">
    <summary>Can I return the product?</summary>
    <p>Yes, within 14 days.</p>
  </details>

  <details class="faq__item" name="faq">
    <summary>How can I pay?</summary>
    <p>By card online or in cash when you receive the order.</p>
  </details>
</div>
```

## Styles and your own icon

```css
.faq { display: grid; gap: 12px; }

.faq__item {
  background: #161b22;
  border: 2px solid #30363d;
  border-radius: 14px;
}

.faq__item[open] { border-color: #7ee787; }

.faq__item summary {
  display: flex;
  justify-content: space-between;
  gap: 16px;
  padding: 18px 22px;
  font-weight: 600;
  cursor: pointer;
  list-style: none; /* hides the standard triangle */
}

.faq__item summary::-webkit-details-marker { display: none; } /* Safari */

.faq__item summary::after {
  content: "+";
  font-size: 1.5rem;
  line-height: 1;
  color: #7ee787;
  transition: transform 0.2s;
}

.faq__item[open] summary::after { transform: rotate(45deg); }

.faq__item p { margin: 0; padding: 0 22px 20px; }
```

## A smooth opening

The new `::details-content` pseudo-element and `interpolate-size` allow animating to `height: auto`. Where they are not supported, the item simply opens at once.

```css
@media (prefers-reduced-motion: no-preference) {
  .faq {
    interpolate-size: allow-keywords;
  }

  .faq__item::details-content {
    height: 0;
    overflow: clip;
    transition: height 0.3s ease, content-visibility 0.3s allow-discrete;
  }

  .faq__item[open]::details-content { height: auto; }
}
```

Read more: [the details element on MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/details).

## Code examples

The demo is in `index.html` and `style.css`. All snippets from the article as separate files:

- [01-html.html](examples/01-html.html)
- [02-styles-and-your-own-icon.css](examples/02-styles-and-your-own-icon.css)
- [03-a-smooth-opening.css](examples/03-a-smooth-opening.css)

---

Author: [Sasha Zimin](https://zimin.dev) · Blog: [blog.zimin.dev](https://blog.zimin.dev)
