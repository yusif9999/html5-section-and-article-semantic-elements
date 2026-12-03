# CodeNotes – Tech Blog Homepage

A simple tech blog homepage built with **HTML5 and CSS only**, no frameworks and no JavaScript.

I built this project to practice what I've learned so far in HTML and CSS, especially **HTML5 semantic tags** and building a **two-column layout with floats**.

<!-- Add a screenshot: save it as images/screenshot.png and remove the comment below -->
<!-- ![CodeNotes screenshot](images/screenshot.png) -->

## Features

- **Sticky header** with a horizontal navigation menu
- **Dropdown menu** under "Categories", built with pure CSS (`:hover`)
- **Blog post cards** with an image, title, date, author, summary, "Read More" button and tags
- **Two-column layout** (posts + sidebar) using `float`
- **Popular Posts** list numbered with **CSS counters**
- **Newsletter form** with custom focus and hover styles
- **Footer** with social media icons

## Built With

- HTML5
- CSS3 (with native CSS nesting)
- [Font Awesome](https://fontawesome.com/) for icons

## What I Practiced

| Topic | Where it's used |
|---|---|
| HTML5 semantic tags | `header`, `nav`, `section`, `article`, `footer` |
| Float & overflow | Two-column layout; `overflow: auto` keeps the container from collapsing |
| Position | `sticky` header, `relative` / `absolute` dropdown, `z-index` |
| Dropdown menu | Showing the submenu on `li:hover` instead of on the link |
| CSS counters | `counter-reset`, `counter-increment` and `::before` for the numbered list |
| Pseudo-classes | `:hover`, `:focus`, `:first-child`, `:last-child` |
| Combinators & attribute selectors | `+` (adjacent sibling) and `a[href="#"]` |
| Opacity & cursor | Image hover effect, pointer cursor on buttons |
| Forms | Styled email input and submit button |
| Icons | Font Awesome icons in the logo, post details, sidebar and footer |

## Project Structure

```
codenotes-blog/
├── index.html
├── style.css
└── images/
    ├── yazi1.svg
    ├── yazi2.svg
    └── yazi3.svg
```

## How to Run

No installation needed.

1. Clone the repository:
   ```bash
   git clone https://github.com/<yusif9999>/html5-section-and-article-semantic-elements.git
   ```
2. Open `index.html` in your browser.

> An internet connection is needed for the Font Awesome icons to load.

## Possible Improvements

- Make the page responsive with media queries
- Add Google Fonts for better typography
- Replace sibling-based selectors with dedicated classes
- Create separate pages for each blog post
