![Nexthorun free responsive navigation menus — conceptual illustration](assets/banner.svg)

# Free Responsive Website Navigation Menus

**Created by Nexthorun** · HTML, CSS and JavaScript resources for web developers and designers.

Discover ready-made navigation designs for websites, landing pages, portfolios, business websites and restaurants. Explore the interactive demonstrations and download editable source packages directly from Nexthorun.

**[Browse and download free navigation menus →](https://nexthorun.com/marketplace/website-products/navigation-menus)** · [Persian collection](https://nexthorun.com/ir/resources/menus) · [Read the licence](https://nexthorun.com/licences/nexthorun-navigation-menus-v1.txt)

## Explore the collection

| Style | Suitable for | Example |
| --- | --- | --- |
| Classic | Business sites and familiar horizontal navigation | [Classic responsive navbar](https://nexthorun.com/marketplace/website-products/navigation-menus/classic-responsive-navbar) |
| Modern | Contemporary landing pages and creative portfolios | [Floating capsule](https://nexthorun.com/marketplace/website-products/navigation-menus/modern-floating-capsule) |
| Premium-style | Editorial, boutique and luxury-inspired designs | [Editorial portfolio](https://nexthorun.com/marketplace/website-products/navigation-menus/premium-editorial-portfolio) |
| Animated | Motion-led and interactive experiences | [Magnetic indicator](https://nexthorun.com/marketplace/website-products/navigation-menus/animated-magnetic-indicator) |
| Restaurant | Food, hospitality and takeaway sites | [Saffron Table](https://nexthorun.com/marketplace/website-products/navigation-menus/classic-saffron-table) |

Premium-style describes the visual style, not a paid tier. The collection is offered free of charge.

## Getting started

1. Visit the [official collection](https://nexthorun.com/marketplace/website-products/navigation-menus).
2. Select a design and explore its interactive demonstration.
3. Download the available source package and read the included terms.
4. Extract the files and follow the package instructions.
5. Replace example links, branding, colours and typography with your own.
6. Test the resulting navigation with mobile devices, keyboard controls and different viewport sizes before publishing.

## Developer example: a simple accessible navigation pattern

The following independent example illustrates a native HTML disclosure navigation. It is not a copy of a downloadable Nexthorun template or the website's application source.

```html
<nav aria-label="Main navigation">
  <details>
    <summary>Explore</summary>
    <ul>
      <li><a href="/">Home</a></li>
      <li><a href="/about">About</a></li>
      <li><a href="/contact">Contact</a></li>
    </ul>
  </details>
</nav>
```

```css
nav {
  font: 1rem system-ui, sans-serif;
  max-width: 100%;
}
nav summary {
  cursor: pointer;
  padding: 0.75rem;
}
nav ul {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  list-style: none;
  padding: 0;
}
nav a {
  display: block;
  padding: 0.75rem;
  color: #164e63;
}
nav :focus-visible {
  outline: 3px solid #0e7490;
  outline-offset: 3px;
}
@media (max-width: 40rem) {
  nav ul { flex-direction: column; }
}
```

Replace the example paths with working routes in your own application. Native details/summary supplies keyboard-operable disclosure without JavaScript. More complex templates may require additional interaction and focus management.

### Before releasing your website

- Ensure every navigation link leads to the correct destination.
- Test keyboard focus and touch targets.
- Check contrast and long translated labels, including right-to-left layouts.
- Respect reduced-motion preferences for animated menus.
- Test dropdowns, overlays and mobile layouts across supported browsers.

## Licence

The [Nexthorun Website Menu Licence v1.0](https://nexthorun.com/licences/nexthorun-navigation-menus-v1.txt) permits use and modification in personal and commercial projects, including client work, subject to its terms. Standalone redistribution of the original menu templates is restricted.

This repository is a resource guide, not a mirror of the template collection. Download the original packages from Nexthorun. Free of charge does not mean public domain or unrestricted open source.

## More developer resources

- [Free Lottie animations — GitHub guide](https://github.com/Nexthorun/free-lottie-animations)
- [Free SVG icons](https://nexthorun.com/resources/icons)
- [Free SVG illustrations](https://nexthorun.com/resources/illustrations)
- [Free design resources](https://nexthorun.com/resources)

## Feedback

Report broken links, share accessibility feedback or suggest new navigation styles through [GitHub Issues](https://github.com/Nexthorun/free-navigation-menus/issues). Please do not include credentials or confidential project information.

If the collection helps your project, consider starring this repository.

**[Nexthorun](https://nexthorun.com)** — free software tools and creative resources.
