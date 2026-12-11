# Econ, Society & Philosophy Masters: Europe

An interactive map and list of **130 English- and German-taught master's programmes in Europe** (plus one in New York from my list) in pluralist and heterodox economics, political economy, socioeconomics, philosophy & economics / PPE, ecological economics, sociology, behavioural economics, economic history and technology policy. 73 of them come from my spreadsheet `Masters_Subjects_with_Programmes_2027_v4.xlsx` and are marked **On my list** with my fit rating. It has filters, personal star ratings, a drag-and-drop ranking, a side-by-side comparison and backup/export.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: layout, styles and logic. |
| `programs.js` | **The data.** All programmes, cities, countries, exchange rates. Edit this file to add or fix programmes. |
| `europe-geo.js` | Country outlines for the base map (Natural Earth, public domain). |
| `README.md` | This file. |

There's no build step and nothing to install. It's plain HTML and JS, and it loads Leaflet (the map library) and Google Fonts from a CDN.

---

## 1. Try it on your computer

Put the 4 files in one folder and double-click `index.html`. It works offline except for the map library and fonts, which need internet.

## 2. Host it on GitHub Pages (free)

1. Create an account at <https://github.com> if you don't have one.
2. Click **New repository** (green button, top-left).
   * Name: something hard to guess, e.g. `masters-map-7k2q`.
   * Choose **Public** (see the privacy note below) and tick **Add a README file**.
   * Click **Create repository**.
3. In the repo, click **Add file → Upload files**. Drag in `index.html`, `programs.js` and `europe-geo.js` (and this README if you want), then click **Commit changes**.
4. Go to **Settings → Pages** (left sidebar).
   * Under **Build and deployment → Source** choose **Deploy from a branch**.
   * Branch: **main**, folder: **/ (root)**. Click **Save**.
5. Wait 1–2 minutes and refresh the Pages settings page. Your link appears at the top:
   `https://YOUR-USERNAME.github.io/masters-map-7k2q/`
6. Open it on your phone and laptop. On a phone you can use **Share → Add to Home Screen** so it opens like an app.

**To update later:** open the file on GitHub, click the ✏️ pencil, edit, and click **Commit changes**. The site updates within about a minute.

### How private is that?

* With a free account, a GitHub Pages site is always **public**: anyone who has the link can open it. A **private repo** can only use Pages with a paid plan (GitHub Pro, about $4/month), and even then the website itself stays public. Only the code is hidden.
* What I've already done: the page has `noindex,nofollow`, so search engines won't list it. With an unguessable repo name, it's effectively an **unlisted link**. That's enough for a personal tool with no secrets in it.
* Your ratings and notes are **never uploaded**. They live only in your own browser (see §4), so other visitors don't see them.
* If you need it **really private** (login required), use **Cloudflare Pages + Cloudflare Access**. It's free for up to 50 users: upload the same folder to Cloudflare Pages, then under *Zero Trust → Access → Applications* add your site and allow only your email address. Netlify's password protection works too, but it needs a paid plan.

## 3. Editing the programme list

Open `programs.js`. Each programme is one block like this:

```js
{ id: "hwr-peei",                       // unique, lowercase, no spaces
  name: "MA Political Economy of European Integration",
  uni: "HWR Berlin (Berlin School of Economics and Law)",
  city: "Berlin",                        // must exist in CITIES at the top
  cc: "DE",                              // country code, must exist in COUNTRIES
  degree: "MA", months: 18, ects: 90,
  fields: ["pluralist", "polecon"],      // keys from FIELDS
  pl: 3,                                 // pluralism 1–3
  cur: "EUR", feeEU: 700, feeNon: 700,   // per YEAR in that currency, null = unknown
  checked: true,                         // true once you've verified it yourself
  url: "https://…",                      // official page ("" = app shows a web-search link)
  note: "Free text shown in details.",
  lang: "English",                       // optional; "German", "English/German", "Unconfirmed"…
  list: true, fit: "Strong",              // optional: on my spreadsheet + my fit rating
  start: "Winter semester (Oct)", startSure: true,
  apply: "15 Mar – 15 May", applySure: true,     // usual application window
  email: "bbzi@hwr-berlin.de", emailSure: true }, // *Sure:false = shown as 'unsure'
```

* **New city?** Add it to `CITIES` as `"City": [lat, lng, population_in_millions, living_cost_per_month]`. You can get coordinates by right-clicking the place in Google Maps.
* **Online programme?** Add `format: "online"`. Living costs are then left out of the total.
* **Exchange rates** are in `RATES` at the top. Update them once a year.
* Don't rename an `id` once you've rated a programme, because your ratings are linked to it.

## 4. Where your ratings are saved

Stars, status (shortlist / maybe / applied / offer / no), notes, your ranking order, your compare list, your weights and your filters are all saved in your **browser's localStorage**. They survive reloads and restarts. But:

* Each browser and device has its **own** copy. Your phone and laptop don't sync automatically.
* Clearing your browser data, or using private/incognito mode, deletes them.
* **Backup / move devices:** *My ranking → Copy my data* (or *Download file*). On the other device, paste it into the box and click **Import**. *Copy ranking as table* pastes straight into Excel or Google Sheets.

---

## 5. Finishing the project: to-do list

### Data (most important)
- [ ] **Check every field marked `unsure`** (start, application window, email). 57 application windows and 72 emails were read on official pages in Dec 2026; the rest are typical patterns or general addresses. Filter: *Only confirmed application dates*.
- [ ] **Verify the programmes marked "⚠ estimate".** Turn on *Only programmes with checked fees* to see the 41 already checked; the rest need verifying. Start with *On my list* + *Not confirmed* language. For each one, open *Search the web*, check the fee, duration, language and that it's still running, then set `checked: true` and fill in `url`.
- [ ] **Add application deadlines.** Add a `deadline: "2027-01-15"` field to each programme; I can wire it into a sort and filter.
- [ ] **Look for missing programmes.** Good sources:
  * Netzwerk Plurale Ökonomik: <https://www.plurale-oekonomik.de/plurale-studiengaenge/>
  * Exploring Economics: <https://www.exploring-economics.org>
  * Rethinking Economics, Heterodox Economics Directory, Mastersportal (search "political economy", "ecological economics", "heterodox")
  * Erasmus Mundus catalogue (joint masters), DAAD International Programmes (Germany)
- [ ] German-taught and bilingual programmes are included; every card shows the teaching language (filter *Language of teaching*).

### Features you could add next
- [ ] Deadline countdown and an "applications calendar" view.
- [ ] Sync between devices: a free backend such as Supabase or Firebase with a simple login.
- [ ] Offline app (PWA): add a `manifest.json` and a service worker.
- [ ] Living costs per city from a real source, plus scholarships per programme.
- [ ] German UI toggle.

When you want any of these, ask for them by name (e.g. "add deadlines").

## Credits
Map: [Leaflet](https://leafletjs.com) · country outlines: [Natural Earth](https://www.naturalearthdata.com) via world-atlas · optional street map: © OpenStreetMap contributors.
