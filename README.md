# Project 07 · Odin Admin Dashboard

A desktop dashboard built for The Odin Project’s Intermediate HTML and CSS course. It brings my practice projects into one dashboard layout with a navigation sidebar, a header with search and account actions, and a main area for project cards, announcements, and trending items. [Odin project assignment](https://www.theodinproject.com/lessons/intermediate-html-and-css-admin-dashboard)

**Live demo** [Open the dashboard on GitHub Pages](https://gregwrightbjj.github.io/odin-admin-dashboard/)

## Visual walkthrough

| Outer grid off | Outer grid on |
| --- | --- |
| ![Dashboard regions stack when the outer grid is off](docs/screenshots/admin-dashboard-stacked-browser.png) | ![Desktop dashboard with the sidebar on the left and projects beside announcements](docs/screenshots/admin-dashboard-grid-browser.png) |

**How to read it.** Start with the dark sidebar. Then look across the header and below it at the project cards and updates.

The sidebar sits beside the header and main content on a wide screen. [Open the project walkthrough](https://github.com/Gregwrightbjj/Full_Stack/blob/main/PROJECT_CHEAT_SHEETS/odin-admin-dashboard.md)

## How the layout works

Follow the search box to see which layout controls it. The outer grid places the header in the upper right. The grid inside the header lines up the search field with the account area. If the search box is too narrow, inspect the header’s columns first. If the whole header is in the wrong part of the page, inspect the outer grid.

```text
┌──────────┬─────────────────────────────┐
│ Sidebar  │ Header → Search and account │
│          ├─────────────────────────────┤
│          │ Main → Projects and updates│
└──────────┴─────────────────────────────┘
```


| Area | Layout choice |
| --- | --- |
| **Whole page** | Named CSS Grid areas place the sidebar in the left column and span both rows. The header and main content share the right column. |
| **Sidebar and header** | Smaller grids align the brand, navigation, search field, and profile. Flexbox lets the action buttons sit in a row and wrap when needed. |
| **Main content** | A two-column grid puts projects beside updates. A nested grid keeps the project cards aligned, while announcements and trending stack on the right. |
| **Icons and typography** | Local SVG files supply the dashboard and search icons. The site uses Roboto with a system-font fallback. |

The sidebar links jump to sections of the page. The search field and action buttons are layout practice and don’t connect to an account service.

## Run it locally

Open `index.html` in a browser. From the project folder in WSL, run:

```bash
# Open index.html in Windows. Expect the sidebar on the left and the search
# field above the project cards. wslpath converts the Ubuntu path for Explorer.
explorer.exe "$(wslpath -w "$PWD/index.html")"
```

## Check the layout

1. Confirm the sidebar runs down the left and the header sits above the main content on the right.
2. Click **Projects**, **Announcements**, or **Trending** in the sidebar and check that the browser jumps to the corresponding section.
3. Check for a white dashboard icon beside the site name and a dark magnifying glass beside the search field.
4. In Chrome DevTools, click the **grid** badges beside `.dashboard` and `.project-grid` to see the outer and nested grids.

To find those badges, press **F12 → Elements**. The browser shows the HTML it loaded. Click the **grid** badge beside `.dashboard` to see the lines that place the sidebar and header. Then click the badge beside `.project-grid` to see the separate grid that places the cards.

**What you just did.** You checked the dashboard in two layers. The outer grid holds the sidebar, header and main area in place. The smaller grid arranges the cards inside the space it was given, so you can change the cards without reshaping the entire page.

## If you get stuck

| What you see | What it means | What to check first |
| --- | --- | --- |
| The sidebar stacks above the header at desktop width. | The browser may be showing the narrow layout or missing the outer grid. | Widen the window. In **Elements → Styles**, select `.dashboard` and look for the active grid rule. |
| The sidebar is right, but all the cards fall into one long column. | The outer grid is working. The card grid needs more space or a different column rule. | Select `.project-grid` and turn on its **grid** badge. Look for separate columns inside the Projects area. |

**How to read it.** Start with the grid badge beside the area that looks wrong. The outer grid places the big regions. The grid inside Projects places the cards.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Dashboard structure, section links, and content. |
| `style.css` | Grid and Flexbox layouts, colors, typography, and icon sizing. |
| `assets/dashboard.svg` | Dashboard outline icon used in the sidebar. |
| `assets/search.svg` | Magnifying glass icon used beside the search field. |

## Credits

- Assignment and design reference from [The Odin Project](https://www.theodinproject.com/lessons/intermediate-html-and-css-admin-dashboard).
- Dashboard and search icons from [Pictogrammers’ Material Design Icons](https://pictogrammers.com/library/mdi/).
- [Roboto](https://fonts.google.com/specimen/Roboto) from Google Fonts.
