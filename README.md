# Reef Response — website

A static site for **Reef Response**, the University of the Virgin Islands' coral restoration
program. No build step, no dependencies — plain HTML/CSS/JS, deployable to GitHub Pages as-is
and straightforward to port into Wix later.

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Home — mission, why reefs matter, key elements of restoration, history timeline |
| `about.html` | Mission & goals, citizen science, bleaching reports, sick-coral ID, team |
| `our-work.html` | Landing page for the three R's, plus Rescue to Reef at Lovango Cay |
| `rescue.html` | Fragments of opportunity, anchor damage, the gene bank, disease treatment, species |
| `research.html` | Monitoring, the artificial reef, room for further projects |
| `restore.html` | Microfragmentation, nurseries, outplanting, coral spawning |
| `outreach.html` | Outreach & education — Corals in the Classroom, teacher contact, community outreach |
| `where-we-work.html` | Interactive Leaflet map of 24 field sites + site index |
| `get-involved.html` | Ways to help (report, donate, partner), partners, downloads |
| `donate.html` | Appeal, impact tiers, giving options (→ GiveSmart) |
| `contact.html` | Contact form, contact details, partners |

## Run it locally

```bash
cd ~/reef-response-site && python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Deploy to GitHub Pages

The remote is already configured: <https://github.com/bradarrington15/website>

```bash
git push -u origin main
```

Then in the repo on GitHub: **Settings → Pages → Source: Deploy from a branch →
`main` / `/ (root)`**.

The site goes live at **<https://reefresponse.org/>** a minute or two later.
All paths in the site are relative, so it works correctly from that subdirectory.

`.nojekyll` is present so GitHub Pages serves every file verbatim.

## Editing

- **Colors, type, spacing** — all in `css/style.css` under `:root`.
  Brand red `#C92838`, brand ink `#231F20`, ocean accents alongside.
- **Map sites** — `js/sites.js`. Each entry has `name`, `lat`, `lng`, `region`, and `type`
  (`"facility"` = red marker, `"site"` = teal). Derived from *Reef Response on the Map.kml*.
- **Navigation** — the `<nav>` block is repeated in the header of each page; update all eleven
  if you add a page. Nav: Our Work is a hover/focus dropdown holding Rescue, Research and Restore. It collapses to a menu button below 1080px (set in both
  `css/style.css` and `js/main.js` — keep the two in sync).
- **Adding a project** — `additional-projects.html` is built to hold several. Copy the
  artificial reef section: a `<section>` with an `id`, a lead `<figure>`, body copy, and an
  optional `.spec` or `.gallery` block.

## Before launch — what still needs content

Everything unfinished is marked in two ways, so you can find it fast:

- `<span class="todo">` — small yellow inline chips
- `<div class="todo-block">` / `.ph` — yellow notice boxes and dashed photo placeholders

Grep for them:

```bash
grep -rn "TODO" --include="*.html" .
```

Outstanding items:

- **Site media** — every site on the map shows a "360° tour coming soon" placeholder until it has a
  `photo`, `video` or `video360` in `js/sites.js` (see below)

Find them all with `grep -rn "class=\"todo" --include="*.html" .`

### Growth scrubber

`index.html` carries a time slider showing one *Acropora prolifera* outplant from 2022 to 2025
(`images/growth/`, driven by the `[data-growth]` block in `js/main.js`). The photo can be grabbed and
dragged as well as the slider moved; position is continuous while dragging, so neighbouring years
blend rather than cut, and it settles on the nearest year when released. Arrow keys step a whole
year.

The source photos were shot from different distances and angles, so each one is cropped to put the
colony's base at the same point in frame, with the crop width chosen so the colony fills a steadily
larger share of it (45%, 62%, 84%) — the growth is real, but the apparent scale is a judgement call,
not a measurement. Channel means are matched halfway towards the middle frame so the cross-fade does
not flash. Originals are in `Desktop/reef response website/APRO/`; two further frames (2022-06 and
2024-10) were left out, the latter because it was shot too close to sit in the sequence.

### Site media on the map

Clicking a marker — or a site name in the index — zooms the map to that location and opens a panel
underneath it. The panel's media slot is driven by two optional fields on each site in
`js/sites.js`:

```js
{ name: "Hull Bay", lat: 18.37, lng: -64.95, region: "St. Thomas — North Shore",
  type: "primary", spawning: false,
  photo: "images/site/hull-bay.jpg",   // a still of the site
  video: "dQw4w9WgXcQ",                // a YouTube video id
  video360: "dQw4w9WgXcQ",             // same, for 360 footage (plays flat in embeds)
  pano: "media/hull-bay-360.mp4" }     // a self-hosted 360 clip, in our own viewer
```

`pano` wins over the others, then `video360`, then `video`, then `photo`.

**Why `pano` exists:** YouTube only offers its drag-to-look player on youtube.com itself. A 360 video
in an embed plays flat on our pages, whatever parameters we pass. So 360 footage we want people to
explore here is hosted in `media/` and drawn by `js/panorama.js`, which paints the video on the
inside of a sphere with three.js (fetched from a CDN the first time a panorama opens). Drag, arrow
keys and the scroll wheel all move the view.

Keep those files under GitHub's 100&nbsp;MB limit. This converter is built into macOS:

```bash
avconvert --source original-360.mp4 --output media/site-360.mp4 \
          --preset Preset3840x2160 --duration 20
```

`media/perseverance-360.mp4` came out of that: 3840x1920, 20 seconds, 56&nbsp;MB. Re-encoding drops
the spherical metadata, which does not matter here — our player is told the footage is
equirectangular.

Better still, export it right and skip the re-encode. In Insta360 Studio: **Export as 360 Video**,
3840x1920, **H.264** (H.265 does not play in Chrome or Firefox), bitrate **16&nbsp;Mbps**. Size in
MB is roughly `Mbps x seconds / 8`, so 30 seconds lands near 56&nbsp;MB.
`media/lovango-360.mp4` came out that way and kept its spherical metadata, so the same file can also
be uploaded to YouTube or Facebook. To check any clip:

```bash
strings video.mp4 | grep -iE "spherical|sv3d|equirect"
```

For a plain YouTube video, paste the id from the watch URL (`youtube.com/watch?v=THIS_PART`). A site
with none of these fields shows the placeholder.

**Moving the clips off this repository.** Git keeps every version of a binary forever, so the videos
only ever add weight, and GitHub Pages serves them against a 100&nbsp;GB/month bandwidth limit — a
few thousand plays. `js/panorama.js` has a `BASE` constant for that day: set it to a bucket
(`'https://media.reefresponse.org/'`, trailing slash included) and the same `pano` filenames in
`sites.js` resolve there instead, with absolute URLs still honoured as-is. The player already sends
`crossorigin="anonymous"`, because a video painted into WebGL from another origin renders black
unless that host returns `Access-Control-Allow-Origin` — set the bucket's CORS policy to allow
`https://reefresponse.org` before flipping `BASE`, and bump the `?v=` on the script tags.

### Search, answer engines and sharing

The site is live at **reefresponse.org**, served by GitHub Pages from this repository. Absolute
URLs (canonical tags, Open Graph, the JSON-LD blocks and `sitemap.xml`) all point at that domain,
`robots.txt` allows crawling and names the sitemap, and no page carries a `noindex` tag. See
**Going live on reefresponse.org** below for how the switch was made.

Every page carries a canonical URL, Open Graph and Twitter card tags, and a 1200x630 share image in
`images/og/` (generated from that page's hero). `sitemap.xml` and `robots.txt` sit at the root;
the sitemap's `lastmod` dates come from each file's last commit, so regenerate it when pages change.

Pages also carry JSON-LD structured data, which is what search engines and AI assistants read for
facts rather than inferring them from prose:

| Page | Nodes |
| --- | --- |
| `index.html` | NGO (name, address, socials, parent university), WebSite, WebPage, VideoObject |
| `about.html` | WebPage + a Person for each team member, generated from the page's own markup |
| `where-we-work.html` | WebPage + an ItemList of all 24 sites with coordinates, from `js/sites.js` |
| `research.html` | WebPage + VideoObject for the deep outplanting documentary |
| all others | WebPage |

One thing to keep in mind: the videos have no `uploadDate`, which Google wants before it will show
a video rich result — add it if you know the dates.

### Going live on reefresponse.org

The domain is registered with Wix and its nameservers are Wix's, but Wix cannot host these files:
its editor only serves pages built in the editor. The site therefore stays on GitHub Pages and the
domain is pointed at it. There are no MX or TXT records on the domain, so no mail to break.

What the switch involved, in the order it was done:

1. Repo Settings - Pages - Custom domain `reefresponse.org`. GitHub commits a `CNAME` file to the
   repo root; from that moment `bradarrington15.github.io/website/` redirects to the domain.
2. DNS at Wix (Domains - Manage DNS Records): four A records on the apex — `185.199.108.153`,
   `185.199.109.153`, `185.199.110.153`, `185.199.111.153` — replacing Wix's `185.230.63.x`
   records, and the `www` CNAME repointed from `cdn3.wixdns.net` to `bradarrington15.github.io`.
   The domain was left assigned to the Wix site; the records held.
3. The `noindex` tags came off all 11 pages and `robots.txt` regained its `Sitemap:` line.
4. Enforce HTTPS in Pages settings, once GitHub had issued the certificate.

The old Wix page paths live on as redirect stubs: `about-us/`, `meet-the-team/`, `get-involved/`,
`restoration/`, `make-a-donation-1/`, `make-a-donation-2-hide-for-now/` and `contact/`. Each is an
`index.html` with a canonical tag and a redirect to its replacement, so inbound links and old search
results still land somewhere sensible. They can go once the old URLs stop appearing in the logs.

Still to do: verify the domain in Google Search Console and Bing Webmaster Tools and submit
`sitemap.xml`. The Wix plan can be downgraded, but keep the domain registration itself.

### Contact form

GitHub Pages can't process a POST, so the form on `contact.html` is submitted by
`js/contact-form.js` to a third-party form endpoint, named in `data-endpoint` on the `<form>`:

it currently points at [Formspree](https://formspree.io) (`https://formspree.io/f/xgaaejre`),
whose free tier carries 50 submissions a month. [Web3Forms](https://web3forms.com) works as a
drop-in replacement: set `data-endpoint` to `https://api.web3forms.com/submit` and add a hidden
`access_key` input. Both take a plain `FormData` POST and answer with JSON, so neither needs a
change to the script.

The script posts in the background and writes the outcome into `#form-status` — the page never
navigates away, and a failed send keeps what the visitor typed.

**While `data-endpoint` is empty the form falls back to composing a `mailto:` to
reefresponse@uvi.edu**, so a message is never silently dropped. A hidden `_gotcha` field catches
bots that fill in every input; both providers honour it.


## Porting to Wix

The page structure maps 1:1 onto Wix pages. Section copy can be pasted straight across.
Two things get rebuilt rather than copied: the **Leaflet map** (use Wix's map widget, with
`js/sites.js` as your coordinate list) and the **contact form** (use Wix Forms).

## Credits

Content adapted from *Reef Response Website Content.docx*. Logo and headshots © Reef Response /
University of the Virgin Islands.
