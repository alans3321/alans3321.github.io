# alansaji.github.io

A plain HTML/CSS personal site. No build step is needed.

## Files

- `index.html`: home page (bio, photo, email, updates)
- `publications.html`: publications
- `css/main.css`: styles
- `assets/cv_alan_saji.pdf`: CV
- `assets/profile.jpg`: profile photo
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Placeholders to fill in

Search the HTML for `placeholder`:

1. **Bio:** in `index.html`, replace the three `<p class="placeholder">` paragraphs. Drop `class="placeholder"` once they are real text.
2. **Email:** in both HTML files, replace `your.email@example.com` and the `[email placeholder]` text. On the home page, also replace the `Email ID:` line.
3. **X / Twitter:** in both HTML files, replace `your_handle` and `[X placeholder]`.
4. **CV:** to update it, overwrite `assets/cv_alan_saji.pdf`, keeping the same file name.

The footer appears in both HTML files, so edit email and X in both.

## Publishing on GitHub Pages

1. Create a **public** repository named exactly `<your-github-username>.github.io`.
2. Upload the *contents* of this folder (including the hidden `.nojekyll`) to the repository root.
3. Under Settings → Pages, set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.
4. The site appears at `https://<your-github-username>.github.io` within a minute or two.

From the command line:

```bash
cd alansaji.github.io
git init && git add . && git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/<your-github-username>/<your-github-username>.github.io.git
git push -u origin main
```

## Adding an update

Copy a `<tr>...</tr>` block in the Updates table in `index.html`. Put the newest update first.

## Adding a publication

Copy one venue `<ul>` plus its `<p class="pub">` block in `publications.html`. Wrap your own name in `<span class="me">`.
