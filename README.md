# Rate Me ✨ — NFC joke app

A single-page "Rate Me" gag for an NFC sticker. Someone taps the sticker → opens
this page → a **random prompt** shows ("Rate me after this hangout", "Was I funny?", etc.)
→ they rate you with stars + sliders → they get an animated `/100` score card,
and the rating is silently saved to a **Google Sheet you own**.

Everything is in one file: `index.html`. No build step, no server.

---

## 1. Edit your prompts (optional)

Open `index.html`, find `const PROMPTS = [ ... ]` near the top of the `<script>`.
Add / remove lines. Each is `{ eyebrow: "small text", title: "big text" }`.

You can also edit `VERDICTS` and `ROASTS` (the funny lines on the result card).

---

## 2. Make the hidden Google Form (so ratings save to you)

1. Go to <https://forms.google.com> → **Blank form**.
2. Add these questions (type shown in parens). Order doesn't matter, names do:
   - `Prompt` (Short answer)
   - `Stars` (Short answer)
   - `Funny` (Short answer)
   - `Weird` (Short answer)
   - `Vibe` (Short answer)
   - `Comment` (Paragraph)
   - `Score` (Short answer)
3. Click the **⋮ menu → Get pre-filled link**. Fill each field with a dummy value
   (e.g. type `1` in each) → **Get link** → **Copy link**.
4. Paste that link somewhere. It looks like:
   `https://docs.google.com/forms/d/e/1FAIpQL.../viewform?entry.1111=1&entry.2222=1&...`
5. From that link, grab:
   - The **form ID** — the `1FAIpQL...` chunk.
   - Each **entry.XXXX** number — one per field, in the order you filled them.

### Now fill in `index.html`

Find the `GOOGLE_FORM` block and replace the placeholders:

```js
const GOOGLE_FORM = {
  action: "https://docs.google.com/forms/d/e/1FAIpQL.../formResponse", // note: formResponse, not viewform
  fields: {
    prompt:  "entry.1111",
    stars:   "entry.2222",
    funny:   "entry.3333",
    weird:   "entry.4444",
    vibe:    "entry.5555",
    comment: "entry.6666",
    score:   "entry.7777",
  },
};
```

> ⚠️ In `action`, the URL must end in **`/formResponse`** (change `viewform` → `formResponse`).

6. In the Google Form, click **Responses → link to Sheets** to see ratings land in a spreadsheet.

> Until you fill these in, the app still works perfectly as a gag — it just won't save.

---

## 3. Host it free on GitHub Pages (one link for the sticker)

1. Create a new GitHub repo, upload `index.html` (and this README).
2. Repo **Settings → Pages** → Source: `main` branch, `/root` folder → **Save**.
3. After a minute your link is:
   `https://YOUR-USERNAME.github.io/YOUR-REPO/`
4. Test it on your phone first.

---

## 4. Load it onto the NFC sticker

1. Get any NFC writer app (e.g. **NFC Tools**, free on iOS/Android).
2. Add a record → **URL/URI** → paste your GitHub Pages link.
3. **Write** it to the sticker. Done — tap to test.

That's it. Tap the sticker anywhere and the random Rate Me card pops up. 🔥
