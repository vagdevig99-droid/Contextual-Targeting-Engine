# Contextual Targeting — Prototype

A working prototype for adding **contextual targeting** to an existing ad server: instead of
targeting ads using cookies, it looks at **what a page is about** and uses that to decide which
ad can run. Built for the Media.net APM case study (Case 4).

The whole thing is a single `index.html` file. No backend, no build step, no dependencies,
no API keys. All data is sample data baked into the page.

---

## Run it

- **Locally:** open `index.html` in any modern browser (Chrome/Safari/Edge). That's it.
- **Hosted:** put `index.html` at the top level of a GitHub repo, turn on GitHub Pages
  (Settings → Pages → Branch: main → root), and use the URL it gives you.

> Tip: before sharing the hosted link, open it in a private/incognito window to confirm it
> loads for someone who isn't signed in.

---

## What it does

You are viewing the tool as an advertiser (a "buyer workspace"). You can switch between three
sample buyers in the top-right — **Kestrel Energy**, **Meridian Private Bank**, **Azura Travel** —
and each sees different pages and numbers based on its own settings.

There are four tabs:

### 1. Reach
Shows how much inventory the buyer's current **keyword blocklist** is removing, and lets you
switch to **suitability tiers** instead (grading pages by how safe they are, rather than banning
whole words). As you change the setting you can see reach go up or down before applying it.

### 2. Inventory
A list of every classified page. Click any page to see:
- what category it is and how confident the classifier is,
- its safety tier and sentiment,
- whether a keyword blocklist would block it vs. what the classifier thinks,
- which ads are eligible to run on it, and which ad wins.

### 3. Performance
Example pilot numbers (reach, revenue, accuracy, etc.) comparing contextual targeting against
a holdout. **These figures are illustrative, not real results.**

### 4. Index
The classification pipeline (crawl → classify → store → serve) and basic coverage stats —
i.e. the data pipeline behind the feature.

---

## How the matching works

Classification is **pre-computed** and stored, so the ad request just looks up the result
(it doesn't run a model while the page is loading).

For each ad request, a campaign is eligible if:
1. its target **topic** matches the page's topic, and
2. the page's classification **confidence** is above the threshold, and
3. the page's **safety tier** is at or above the campaign's floor, and
4. the page **sentiment** is one the campaign allows.

Among eligible campaigns, the **highest bid wins**. Pages at the lowest safety tier ("Floor")
are never served to anyone.

**Fallback:** if a page is new and not classified yet, it gets a best-guess category from the
site/section until the real classification catches up — the ad request is never held up.

---

## Notes

- All advertiser and publisher names are made up.
- The article set is a small sample (~21 pages) standing in for a much larger index.
- Pilot metrics on the Performance tab are illustrative placeholders.
- Classification here uses simple rules on sample data; a real version would use a proper
  content classifier.

---

## Files

- `index.html` — the entire prototype (open or host this).
