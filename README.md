# Lab 7: End-to-End Testing with Jest-Puppeteer

## Check Your Understanding

### 1) Where would you fit your automated tests in your Recipe project development pipeline?

Within a GitHub Action that runs whenever code is pushed.Automated tests should be in CI so every push and pull request is validated consistently. This also means we are not relying on each developer to remember to run them locally. That catches regressions early, before broken code is merged or deployed. Running tests only after all development is finished delays feedback and makes failures harder to isolate. Running them manually before pushing is useful as a habit, but it should complement CI—not replace it—because local environments and habits can differ between teammates.

### 2) Would you use an end-to-end test to check if a function is returning the correct output?

No. End-to-end tests simulate real user behavior in the browser across the full application stack. Checking whether a single function returns the right value is something to be done with unit test since it is faster and tremndously easier to isolate an issue with.

### 3) What is the difference between navigation and snapshot mode?

**Navigation mode** loads the page fresh (like a user opening a link) and audits it during and right after that load. It can measure load-time performance metrics (for example LCP, Speed Index, and Time to Interactive) because it captures the full navigation lifecycle. It does not follow user interactions afterward, so it cannot judge how the page behaves when you click buttons or update the cart.

**Snapshot mode** audits the page exactly as it exists at one moment in time—no new navigation and no simulated click path. It is useful for checking the current DOM and accessibility of what is on screen (for example contrast, labels, and landmarks). It does not measure JavaScript execution during load or how the DOM changes over time, so it is a poor choice for performance tuning of dynamic behavior.

In short: navigation mode answers “how well does this page load?” while snapshot mode answers “how good is the page right now?”

### 4) Name three things we could do to improve the CSE 110 shop site based on the Lighthouse results.

1. **Add a viewport meta tag** — Lighthouse flags that the page is missing `<meta name="viewport" content="width=device-width, initial-scale=1">`. Adding it improves mobile layout and can reduce mobile load delays.

2. **Set a `lang` attribute on `<html>`** — The report notes `<html>` has no `lang` attribute. Adding something like `lang="en"` helps screen readers pick the correct language and improves the accessibility score.

3. **Improve how product images are delivered** — The Largest Contentful Paint element is a product image loaded from an external URL (`fakestoreapi.com`), and the page loads many large images at once. We could lazy-load offscreen images, serve resized or WebP versions from our own host, and add `loading="lazy"` so initial paint is faster and performance scores improve.

(Other valid improvements from the same report include adding a **meta description** for SEO, using **longer cache lifetimes** for static assets, and reducing **render-blocking** CSS such as `main.css`.)