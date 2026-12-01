# osurbek.github.io

My personal academic website: **https://osurbek.github.io**

It is plain HTML and one CSS file. There is no build step, no Jekyll and no GitHub Action:
GitHub Pages serves the files exactly as they are in this repository.

## What each file is

| File                      | What it is                                         | URL               |
| ------------------------- | -------------------------------------------------- | ----------------- |
| `index.html`              | Home page: bio, photo, address, news               | `/`               |
| `publications/index.html` | Research: publications + working papers            | `/publications/`  |
| `cv/index.html`           | CV cards + red PDF button                          | `/cv/`            |
| `teaching/index.html`     | Teaching (exists, but not linked in the menu yet)  | `/teaching/`      |
| `404.html`                | "Page not found", sends visitors home after 3 s    | any unknown URL   |
| `style.css`               | All the styling (colors, fonts, layout)            |                   |
| `assets/prof_pic.jpg`     | Profile photo                                      |                   |
| `assets/cv.pdf`           | CV PDF behind the red button                       | `/assets/cv.pdf`  |
| `robots.txt`              | Tells search engines they may index the site       |                   |
| `.nojekyll`               | Empty file. Tells GitHub **not** to run Jekyll. Keep it. |             |

Each page is a folder with an `index.html` inside, so URLs look like `/cv/` instead of `/cv.html`.

Every page has the same three parts:

```html
<nav class="navbar"> ... the menu ... </nav>
<main class="container">
  <!-- ===== CONTENT START ===== -->
  ... this is what you edit ...
  <!-- ===== CONTENT END ===== -->
</main>
<footer> ... </footer>
```

---

## 1. Preview locally

In the repository folder run:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000. Reload the browser after saving a file. Stop the server with `Ctrl+C`.

(Opening `index.html` by double-clicking does **not** work properly, because links like `/style.css` need a server.)

## 2. Publish

```bash
git add -A
git commit -m "Update website"
git push
```

The change is live about 1 minute after pushing to `main`.

## 3. Edit text

Open the page's `index.html` and edit between `CONTENT START` and `CONTENT END`. A few HTML basics:

| You want         | Write                                                  |
| ---------------- | ------------------------------------------------------ |
| A paragraph      | `<p>Some text.</p>`                                    |
| Bold             | `<strong>bold</strong>`                                |
| A link           | `<a href="https://example.com">link text</a>`          |
| Link in new tab  | `<a href="https://example.com" target="_blank" rel="noopener">link</a>` |
| A heading        | `<h2>Heading</h2>`                                     |
| A bullet list    | `<ul><li>first</li><li>second</li></ul>`               |
| A comment (hidden) | `<!-- not shown on the website -->`                  |

## 4. Add a news item

In `index.html`, copy the first `<li>` in the news list and edit it. Newest goes on top:

```html
<ul class="news">
  <li><strong>Mar 15, 2026</strong>: My new news item, with an <a href="https://...">optional link</a>.</li>
  <li><strong>Jan 09, 2026</strong>: In spring 2026, I will be visiting ...</li>
```

## 5. Add a paper

In `publications/index.html`, copy one `<div class="paper"> ... </div>` block and edit it:

```html
<div class="paper">
  <div class="title"><a href="https://arxiv.org/abs/..." target="_blank" rel="noopener">Title of the paper</a></div>
  <div class="authors">Coauthor One, Coauthor Two, and Oliver Surbek</div>
  <div class="venue">Journal Name, 2026</div>   <!-- for publications; for working papers just <div>2026</div> -->
  <div class="links">
    <a href="https://doi.org/..." target="_blank" rel="noopener">Journal</a>
    <a href="https://papers.ssrn.com/..." target="_blank" rel="noopener">SSRN</a>
  </div>
</div>
```

- The **title is a link** to the main version of the paper (usually arXiv). Clicking it opens that page.
- Put `<h2 class="year">2026</h2>` above the first paper of a new year (the light-grey year on the right).
- Buttons are just links inside `<div class="links">`. Add or remove as many as you like.

### When a working paper gets published

1. Cut the paper's block from "Working Papers" and paste it under "Publications" (newest on top).
2. Change the `<div>2025</div>` line to `<div class="venue">Journal Name, 2026</div>`
   (or `Journal Name (forthcoming)` until it is out) and add a `Journal` button with the DOI link once there is one.
3. If a section becomes empty, wrap it in `<!-- ... -->` to hide it until it has papers again.

## 6. Add a new page (example: Teaching)

The Teaching page already exists at `teaching/index.html`. It is just not in the menu yet. To create **any** new page, for example "Talks":

1. **Copy a page:** copy the folder `teaching/` to `talks/`, so you have `talks/index.html`.
2. **Edit it:** change `<title>Teaching | Oliver Surbek</title>` to `<title>Talks | Oliver Surbek</title>`, the `<h1>`, and the content between the CONTENT markers.
3. **Add it to the menu on every page.** In **each** of these files, add one line to the `<ul>` inside `<nav>`:
   `index.html`, `publications/index.html`, `cv/index.html`, `teaching/index.html`, `404.html`, and the new page itself.

   ```html
   <ul>
     <li><a href="/">About me</a></li>
     <li><a href="/publications/">Research</a></li>
     <li><a href="/cv/">CV</a></li>
     <li><a href="/talks/">Talks</a></li>      <!-- new line -->
   </ul>
   ```

4. **Highlight it on its own page:** in `talks/index.html` only, add `class="active"` to the new link and remove it from the others.
   The active link is the red one in the menu:

   ```html
   <li><a href="/talks/" class="active">Talks</a></li>
   ```

5. **Check you didn't miss a file.** Every page should print the new link:

   ```bash
   grep -L 'href="/talks/"' index.html */index.html 404.html
   ```

   This prints the files that are **missing** the link. No output means everything is OK.

6. Preview (step 1), then publish (step 2).

**Teaching:** to put the existing Teaching page live, do steps 3–6 with `/teaching/` and `Teaching`.

## 7. Replace the CV PDF or the photo

Overwrite `assets/cv.pdf` or `assets/prof_pic.jpg` with a new file of the **same name**, then publish.
Keep the photo small (about 1000 px tall, under 300 KB). On a Mac:
`sips -Z 1000 new_photo.jpg --out assets/prof_pic.jpg`

## 8. Change the look

Everything is in `style.css`, with comments per section. The accent color (links, active menu item, badges) is one line at the top:

```css
--accent: #b71c1c;
```

## Setup notes (one-time, already done)

- GitHub → Settings → Pages → **Source: Deploy from a branch → `main` / `(root)`**.
- `index.html` contains the Google Search Console verification tag (`google-site-verification`). Keep it.
- The old al-folio/Jekyll version of the site is saved in git under the tag `al-folio-final`.
