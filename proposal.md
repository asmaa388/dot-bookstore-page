# Dot Bookstore: Website Overhaul Proposal

Author: Asmaa Elrefai · Group 3 · 2 January 2027

## 1. Today’s site

The current page has a welcome header, an empty main section and a footer. It uses one stylesheet and is set up for mobile screens. The older hand-edited site has an out-of-date book list, is slow on phones and offers no way to order or to be notified.

Three problems from the audit of the current page:

- The browser requests `/favicon.ico`, gets a 404 and logs an error.
- The page has no meta description, so search engines have no summary from us to show.
- `style.css` blocks the first render until it has downloaded.

## 2. Lighthouse audit (Mobile)

| Category       | Score | Top finding                                                         | Fix                                                                             |
| -------------- | ----- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Performance    | 100   | Render-blocking request: `style.css` (310 bytes)                    | Keep the file small, or inline it in `index.html` if it starts to slow the page |
| Accessibility  | 100   | No failed automated checks                                          | Keep it by checking contrast, alt text and form labels on new pages             |
| Best Practices | 96    | Console error: `https://asmaa388.github.io/favicon.ico` returns 404 | Add a favicon file and link it with `<link rel="icon">` in `<head>`             |
| SEO            | 90    | Document does not have a meta description                           | Add `<meta name="description">` in the `<head>` of `index.html`                 |

Lighthouse also noted that `style.css` is cached for only 10 minutes. GitHub Pages sets this, and the estimated saving is 0 KiB, so no change is needed now.

![Lighthouse scores](images/lighthouse-before.png)

## 3. Goals

- Score 95 or more in all four Lighthouse categories on Mobile for every new page (today: 100, 100, 96, 90).
- Keep Largest Contentful Paint at 2.5 seconds or less on the home, catalogue and About pages, measured with Lighthouse on Mobile before each release.
- Store 100% of valid “Notify me” submissions, checked with an automated test before each release.

## 4. Proposed site

| Page or feature      | Type       | Why                                                         |
| -------------------- | ---------- | ----------------------------------------------------------- |
| Home and About       | Static     | The content rarely changes and loads quickly.               |
| Searchable catalogue | Full-stack | Books and stock change often and must come from a database. |
| “Notify me” form     | Full-stack | Leads must be validated, stored and kept private.           |
| Sales lead list      | Full-stack | Only signed-in staff may view and update leads.             |

All pages will be designed for phones first.

## 5. Tools

- HTML, CSS and JavaScript for the front end.
- A REST API built with Node.js and Express.
- A PostgreSQL database for books and leads.
- GitHub Pages for the front end, and a separate HTTPS host for the API and database, because GitHub Pages only serves static files.
- Git, GitHub and Lighthouse for teamwork and quality checks.

## 6. Plan

1. **Phase 1:** fast, accessible Home and About pages over HTTPS, which fixes what visitors experience today.
2. **Phase 2:** the book database, catalogue API and search.
3. **Phase 3:** the “Notify me” form, lead API and sales sign-in, which depend on the catalogue.

## 7. How we work

- `main` always holds the working site, and nobody pushes to it directly.
- Each task gets its own short branch, such as `feat/catalogue-search`.
- Every change goes through a pull request with at least one teammate’s review.
- The author fixes the comments, then merges after approval.

## 8. Risks

| Risk                                  | What we would do                                                                             |
| ------------------------------------- | -------------------------------------------------------------------------------------------- |
| The book list goes out of date again. | Give staff one simple way to update stock and name an owner for it.                          |
| Lead data is exposed or misused.      | Use HTTPS, require sign-in for staff, collect only what is needed and support unsubscribing. |

## Part A answers

### 1. Static site or full-stack web app?

A static site serves ready-made files, while a full-stack app adds an API and a database so content can change and data can be saved. The About page fits a static site because its content rarely changes and it is fast and cheap to host on GitHub Pages. The catalogue should be full-stack, since customers need to search it and stock changes often. The “Notify me” form also needs to be full-stack, because each lead must be validated, stored privately and shown to the sales team.

### 2. The three most important problems on the old site

The 2.4 MB hero photo and 7.8 s Largest Contentful Paint hurt phone users, who may leave before the page appears, so I would resize and compress the photo, serve it as WebP or AVIF and load it early. Loading over `http://` puts every visitor at risk of having data read or changed on the way, especially through a form, so I would enable HTTPS and redirect all HTTP requests to it. Light grey text and covers without alt text hurt people with low vision and screen reader users, so I would darken the text to at least a 4.5:1 contrast ratio for normal text and describe each cover in its alt text.

### 3. Build order and teamwork

First, the team should build fast, accessible static pages over HTTPS, because this fixes today’s most visible problems with the least work. Second, it should build the database, catalogue API and search, since customers need an accurate book list. Third, it should add the “Notify me” form and sales view, which depend on knowing which books are out of stock. Each developer works on a separate branch and opens a pull request, so a teammate reviews the change before it is merged into `main`. Developers update their branches from `main` often and resolve conflicts together, so nobody’s work is overwritten.
