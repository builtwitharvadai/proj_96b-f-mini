# Verification

Manual verification notes for confirming the page loads correctly, both locally and once published via GitHub Pages.

## 1. Local check

Open `index.html` directly in a browser, or serve it locally:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000/

**Expected:** The text "Hello World" is visible on the page, and the browser DevTools console shows no errors.

## 2. Static content check

Run the following checks from the repository root:

```
grep -i "Hello World" index.html
```
Expected: a match is found.

```
grep -iE "<style|<script|stylesheet" index.html
```
Expected: no matches (no inline/embedded styles or scripts, no stylesheet references).

```
test -f package.json && echo "package.json exists (unexpected)" || echo "no package.json (expected)"
```
Expected: "no package.json (expected)".

## 3. GitHub Pages check

After pushing to the `main` branch and waiting for the GitHub Pages build to complete:

- Open `https://<owner>.github.io/<repo>/` in a browser, or run:

```
curl -s https://<owner>.github.io/<repo>/ | grep "Hello World"
```

**Expected:** HTTP 200 response and the response body contains "Hello World".

## 4. Results

| Date | Verifier | Local result | Pages URL result | Notes |
|------|----------|---------------|-------------------|-------|
|      |          |               |                   |       |
