# Design System

## Overview

Best Bites Around the World uses an editorial, image-led travel-and-food guide style. The visual identity should feel warm, personal, cultured and unhurried.

## Color

| Token | Value | Use |
| --- | --- | --- |
| Wine | `#5a0907` | Primary header, hero and dark calls to action |
| Wine Dark | `#350302` | Footer |
| Cream | `#f7f3ed` | Main page background |
| Pink | `#ead7d4` | Pull quote and soft section background |
| Gold | `#b69b57` | Reserved accent; use sparingly |
| Ink | `#241816` | Primary text on light backgrounds |
| White | `#ffffff` | Header/navigation text and cards |

Wine and cream provide the strongest brand contrast. Keep overlaid text high-contrast and verify accessibility; do not place small white text on low-contrast photography.

## Typography

- Display/headings: Georgia or another classic serif fallback.
- Supporting text and labels: Arial or a similar sans-serif fallback.
- Page headings and editorial titles use a large, normal-weight serif treatment.
- Eyebrows, navigation and buttons use uppercase/small-tracked sans-serif text.
- Body copy uses generous line height for readability.

## Spacing

- Large editorial sections use approximately 70–90px vertical padding.
- Section horizontal padding is approximately 8vw.
- Header horizontal padding is approximately 5vw.
- Standard component gaps range from 18px to 24px.
- Compact internal card padding is approximately 22–28px.

## Shape and Borders

- The current interface is mostly borderless and image-led.
- Buttons use a 1px outline in the current text color.
- Filter fields use restrained 1px neutral borders.
- Rounded corners and heavy shadows are intentionally avoided.

## Layout

- Use CSS Grid and Flexbox for page structure.
- Home and city-detail heroes split roughly 1fr / 1fr on wide screens.
- Place cards use a three-column desktop grid.
- Food rankings use a horizontal rank/image/content arrangement on desktop.
- Break to a single-column layout on small screens.
- Navigation wraps or stacks at narrow widths without hiding links.

## Components

### Header and Navigation

- Wine background, light text, compact sans-serif links.
- Brand is an uppercase, letter-spaced serif/sans hybrid label.
- City Detail is not a main-navigation item; city cards and other contextual links reach it.

### Editorial Hero

- Wine text panel paired with a large image.
- Large serif headline and concise supporting copy.
- Primary outline button.

### Cards

- White card backgrounds.
- Fixed, cropped images with consistent card heights.
- Destination cards link to `destination.html?city=<slug>`.

### Filters

- Search and dropdown controls with visible labels.
- Reset control and live result count.
- Empty state appears when no items match.

### City Gallery

- Feature image is intentionally larger than gallery images.
- Gallery food photos use consistent height and `object-fit: cover`.
- Captions use semantic `<figure>/<figcaption>` structure.

### Rankings

- Fixed, numbered top-five list.
- Rank, image and content remain visually distinct.
- Ranking is not presented as a filterable collection.

## Accessibility

- Use semantic header/main/footer structure and one h1 per page.
- Maintain meaningful alt text and visible focus styles.
- Label filter controls explicitly.
- Preserve AA contrast for normal and large text.
- Respect `prefers-reduced-motion`.

