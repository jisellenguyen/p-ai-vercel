# Accessibility Simulator

An interactive tool for learning about accessibility, allowing you to experience a website the way people with different visual and accessibility needs do.
Switch on color blindness, low contrast, larger text, reduced motion, or hidden focus indicators, and see how the web page changes!

**Live demo:** https://jisellenguyen.github.io/accessibility-simulator/accessibility-simulator.html

<img width="100%" alt="Accessibility Simulator showing simulation controls and a sample page" src="https://github.com/user-attachments/assets/9d6908f4-bd7a-4ca6-add3-988e7beda5da" />


## Why

Accessibility guidelines are easy to read and easy to forget. Seeing a page
through someone else's eyes makes the problems concrete. This simulator is
meant for designers, developers and students learning inclusive design.

## Features

| Simulation | Options | What it shows |
|---|---|---|
| Color vision | Normal, Deuteranopia, Protanopia, Tritanopia | How color-blind users see your palette |
| Contrast | Normal, Low | Why low-contrast text fails readability |
| Motion | Normal, Reduced | Respecting users who are sensitive to animation |
| Text size | 16px, 20px, 24px | Whether layouts hold up when text is enlarged |
| Focus indicators | Visible, Invisible | Why keyboard users need a visible focus ring |

The simulator shows a warning when a setting creates an accessibility barrier,
such as low contrast or a missing focus indicator.

## Getting started

No install or build step is needed.

- **Online:** visit the [live demo](https://jisellenguyen.github.io/accessibility-simulator/accessibility-simulator.html).
- **Locally:** clone the repo and open `accessibility-simulator.html` in a browser.

```bash
git clone https://github.com/jisellenguyen/accessibility-simulator.git
cd accessibility-simulator
```

Then double-click `accessibility-simulator.html`, or open it from your browser.

> An internet connection is required, because React, Babel and Google Fonts
> load from CDNs.

## How it works

- A single HTML file using **React 18** with in-browser **Babel**, so there is no bundler.
- Color blindness is simulated with SVG `feColorMatrix` filters.
- Contrast, motion, text size and focus are controlled with CSS custom properties.
- Hosted on **GitHub Pages**.

## Contributing

Suggestions and bug reports are welcome. Feel free to open an issue.
