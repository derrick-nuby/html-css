# HTML & CSS — Mahama starter files

Two starter kits: `community-hub` for teaching on Days 1 and 2, `hackathon` for Day 3.

## Download

On GitHub, click the green **Code** button, then **Download ZIP**. **Extract the ZIP before you open anything.** Then in VS Code: **File → Open Folder → community-hub**.

```
html-css/
│
├── community-hub/              ← Day 1 and Day 2
│   ├── index.html              starter page, with gaps to fill
│   ├── index.css               starter styles, with gaps to fill
│   ├── pictures.html           a viewer showing every picture + file name
│   └── images/                 14 general pictures (PNG)
│
└── hackathon/                  ← Day 3
    ├── index.html              blank-themed starter, same shape as community-hub
    ├── index.css
    ├── pictures.html
    ├── images/                 the same 14 general pictures
    │
    ├── 1-school-club/          one folder per project idea
    │   ├── index.html          themed starter (works straight away)
    │   ├── index.css
    │   ├── pictures.html
    │   └── images/             10 pictures for this project
    ├── 2-restaurant/
    ├── 3-green-campaign/
    ├── 4-portfolio/
    └── 5-weekend-guide/
```

## How the templates work

Every `index.html` **opens and displays correctly with nothing added.** Everything on it is HTML the students already know: headings, paragraphs, lists, a table, a link, and all three ways of adding CSS.

Everything **new** is a numbered `TODO` comment that sits exactly where the work goes. There are 8 TODOs in the HTML and 10 in the CSS. They map onto the days:

| TODO | Topic | Day |
|---|---|---|
| HTML 1, 2 | Semantic structure, navigation menu | 1 |
| HTML 3 | Images, `src`, `alt`, relative paths | 1 |
| HTML 4, 5, 6, 8 | Sections, cards, ids, footer | 1 |
| HTML 7 | A form with labels and `required` | 2 |
| CSS 1, 2, 3 | Reusable class, id rule, card class | 1 |
| CSS 4, 5, 6 | Flexbox container, flexible cards, menu bar | 2 |
| CSS 7, 8, 9, 10 | Responsive images, form, hover/focus, media query | 2 |

The CSS stubs are written with **empty braces**, so nothing happens until a student fills them in. Deleting the TODO comment as you finish it gives a visible sense of progress.

## It breaks the way it should

Nothing in these files hides a mistake. Tested:

| Student mistake | What happens |
|---|---|
| `src="spot-nature.png"` instead of `src="images/spot-nature.png"` | Broken-image icon. The correct one beside it still loads. |
| `content-section { }` instead of `.content-section { }` | Nothing at all happens, silently — exactly the misconception to teach. |
| Missing `</section>` | The section swallows everything after it. The layout visibly collapses. |
| `href="schedule"` instead of `href="#schedule"` | The link goes nowhere. |
| `id` and `href` spelled differently | The link goes nowhere. |

There is **no JavaScript anywhere** in this pack, so nothing is being patched up behind the scenes.

## Pictures

All 64 pictures were drawn for this course. They are original artwork, so there is no attribution requirement and no licence to track — students can use, change and share them freely.

They are **PNG files**, so a double-click opens them in the normal photo viewer on any machine — no browser or special app needed. Heroes are 1440 × 810, card pictures 960 × 720, and bands 1440 × 300, which is plenty for a web page and still small enough to copy around (about 1 MB in total).

Each project folder has **two options for every picture slot**:

* `hero-a.png` / `hero-b.png` — the big picture at the top
* `card-*-a.png` / `card-*-b.png` — one pair per content card
* `band-a.png` / `band-b.png` — a decorative strip

Open `pictures.html` in any folder to see them all with their file names.

## Before the first lesson

1. Copy the whole folder onto each machine, or hand it out as a ZIP.
2. **Extract the ZIP first.** Opening an HTML file from inside a ZIP will break every image path.
3. Open the folder in VS Code — the folder, not just the file.
4. Open `index.html` in a browser. Save with Ctrl+S, then refresh.

No internet, terminal, package manager or VS Code extension is needed.
