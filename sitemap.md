# Site map

## Pages

| Page title | Filename |
| --- | --- |
| Home | `index.html` |
| About Me | `about.html` |
| Places I've Visited | `cities.html` |
| City Bite Detail | `destination.html?city=slug` |
| Favorite Bites | `favorites.html` |

## Page Content

### Home

- Large editorial hero featuring the working title and `assets/nyc/Kru.jpg`.
- Short introduction to the food-focused travel guide.
- Three repeated feature cards: Places I've Visited, a city-detail entry, and Favorite Bites.
- Includes the `assets/japan/tokyo1a.mp4` Tokyo video with native playback controls.
- Primary links to About and the featured content.
- No filter on this page.

### About

- Personal introduction and statement of purpose: documenting favorite bites from places visited.
- Editorial image and a short statement about the guide's food-first approach.

### Places I've Visited

- Overview cards linking to places and the bites associated with them.
- Destinations: NYC, Mexico City, Madrid, Barcelona, Tokyo, Kyoto, Paris, New Orleans, London, Oslo, Malmo, Copenhagen, Dublin, Galway, Guangzhou, Taipei, Singapore and Hong Kong.
- Repeated destination cards with city, country and food-focused description.
- Interactive search and country filter.
- Live result count, reset control and empty state.

### City Bite Detail

- Shared `destination.html` template selected by a `city` query parameter.
- Dedicated city detail for NYC, Mexico City, Madrid, Barcelona, Tokyo, Kyoto, Paris, New Orleans, London, Oslo, Malmo, Copenhagen, Dublin, Galway, Guangzhou, Taipei, Singapore and Hong Kong.
- Displays a featured image, city/country copy and a photo gallery from the applicable `assets` folder.
- Gallery photos are uniformly sized and have configurable captions.
- Cards from Places I've Visited open the matching city detail.
- The Tokyo city detail includes `assets/japan/tokyo1a.mp4`.
- City Bite Detail is not in the main menu.

### Favorite Bites

- A ranked list of the author's five favorite bites: 1. Kru, 2. Madrid, 3. Guangzhou, 4. Tokyo 1, 5. Taipei.
- Five repeated ranking cards with rank number, image, destination label, bite title and description.
- No filter or reset control; ranking is fixed.

## Navigation

- Main navigation appears in the header on every page.
- Wide navigation shows Home, About, Places and Favorite Bites.
- City Bite Detail remains available from destination cards but is not a main-menu item.
- On narrow screens, navigation wraps while remaining visible.
- Place and bite cards and primary calls to action link to related pages.
