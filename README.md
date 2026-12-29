# OpsDesk: Design tokens and mobile-first CSS

## CSS architecture (`style.css`)
- Tokens in `:root`: brand colors, type scale, spacing, radii, shadow, speed
- Mobile-first grid with breakpoints at 768, 1024 and 1440px (base covers 320px)
- Glassmorphism, soft shadows, hover transitions, reduced-motion support
- Light and dark themes with `light-dark()` and a toggle button

## Run
`python -m http.server 8000`

## Screenshots
Taken with headless Chromium (Playwright) at four widths.
![employees-1024.png](screenshots/employees-1024.png)
![employees-1440.png](screenshots/employees-1440.png)
![employees-320.png](screenshots/employees-320.png)
![employees-768.png](screenshots/employees-768.png)
![index-1024.png](screenshots/index-1024.png)
![index-1440.png](screenshots/index-1440.png)
![index-320-theme.png](screenshots/index-320-theme.png)
![index-320.png](screenshots/index-320.png)
![index-768.png](screenshots/index-768.png)
