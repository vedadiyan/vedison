# Vedison Framer site: handoff for a new chat

Attach this file **and `vedison-image-kit.zip`** at the start of the new chat and say: "Continue working on my Framer site using this handoff. Use the image kit for any new images."

> **Updated 2026-11-27.** Sections 1–9 are the original handoff. Where they conflict with **sections 10–14** (added after the blue-theme work), **10–14 win**. In particular the project ID, live URL and palette in sections 1 and 8 are out of date.

---

## 1. Project

| Item | Value |
|---|---|
| Owner | Pouya Vedadiyan (GitHub: Vedadiyan), born 1987 |
| Business | Vedison: engineering studio (platform, cloud, software, AI, data engineering, support, OSS Premium) |
| Framer project ID | ~~`DTeMX2Rh3VNuhT7Uvaac`~~ (archived). **Current: `FSoDxey3rTuC0e4FGTca` ("Vedison (current)")**. See section 10. |
| Live URL | https://vedison.io (production, per `api.publishing.status()` on 2026-11-27) |
| Domain | Registered at Namecheap; not connected yet (needs a paid Framer plan) |
| Form email | pouya.vedadiyan@gmail.com |
| Publishing | The user publishes manually. Never auto-publish. |

Open with Framer `open_project` → `FSoDxey3rTuC0e4FGTca` (the old ID is archived). Session handles expire, so get a new one. Check the active branch before editing (section 10).

---

## 2. Standing rules from the user (follow strictly)

1. **Left, right, top and bottom margins must always be equal.** Cards and sections use the same padding on every side (65px on desktop, 24px on phone for most cards).
2. **Do proper checks. "I should not find your mistakes."** After every change, take screenshots of **desktop, tablet and phone**. Check alignment, overflow, equal card heights and borders.
3. **No duplicated pages or content.**
4. **No human photos.** Use dark/orange designed mockups (SVG) instead.
5. Use the user's **white V logo**.
6. **No X/Twitter.** The user has no X account.
7. **No direct GitHub links**, except the footer GitHub icon (→ https://github.com/Vedadiyan) and the project cards. Every other "projects" link goes to `/projects`. No "70+ repos" claims anywhere.
8. Don't invent facts (dates, certifications, years of experience). Ask instead.
9. Change only what's asked. The user objects to unrequested extras (e.g. a security section added to the home page was rejected).
10. Languages: **Go, C, Zig, C#, Java, JavaScript (Node.js)**. **No C++.**

---

## 3. Site map (page node IDs)

| Path | Page ID | Notes |
|---|---|---|
| `/` | augiA20Il | Home. Main container `ST5qNPzGj`. Breakpoint replica prefixes: tablet `X6BV_pS0L`, phone `j7elMKdVR` |
| `/features` | Cf5t0MizS | **Services page.** Breakpoints: desktop `FPSmGNmjE`, tablet `ONaprs0Tt`, phone `pPpCTMhA7` |
| `/projects` | jOzLpMfCQ | CMS grid of projects |
| `/careers` | asjxLFXg1 | CMS careers list |
| `/careers/:slug` | mZU5mzY3x | Career detail + application form |
| `/blog` | qxPkyPZy4 | Featured post + list |
| `/blog/:slug` | dS2Mzenme | Blog detail + related posts + CTA |
| `/about` | MkpMjgmuW | Replica prefixes `RwIqTaJgi`, `UpziHveKr` |
| `/contact` | cXX7MTboz | Replica prefixes `VVQY0ck2Z` (tablet), `u_BeAraqX` (phone) |
| `/faq` | rax1_HlIQ | Replica prefixes `u2TggfFQw`, `Hcx2Thxpx` |
| `/pricing` | YcYHoMx7s | "Plans" |
| `/oss-premium` | TlDxHMfsB | |
| others | | /privacy-policy, /brand, /affiliate, /changelog, /coming-soon, /404 (template leftovers) |

### Navigation (component `c6tttaxhR`)
- Desktop nav items were **detached (flattened)** to fix a background glitch on hover. **Do not turn them back into component variants.** Hover is done with the CSS link style preset **"Link – 02" (`zWSh9XRYy`)**.
- Desktop order: Services ▾, Company ▾ (Contact, About, FAQs), Projects, Careers, Blog. Then the "Book a Call" button → /contact.
- Mobile menu: Services, OSS Premium, Projects, Careers, Plans, About, Blog; small links Contact, FAQs.

### Footer (`hvgDmQ29g`)
- Vedison column: Services, Projects, Blog, About, Careers, Plans, Contact, FAQs.
- Open Source column: All projects, Protolizer, GenQL, AutoMapper, Vedio, LokiClient (all → /projects).
- GitHub icon `X8i4JxoP2` → https://github.com/Vedadiyan (new tab). X icon removed.

---

## 4. CMS collections

### Projects (`ceriuzlSV`)
Order: GenQL, EXQL, Protolizer, Zenith, Vapor, Vedio (Dependency Injection), AutoMapper, LokiClient. Only these 8.
Grid `TwjC4XBc0`: 4 columns on desktop, 2 on tablet, 1 on phone; card `l3IB42AZ1`.

### Blog (`FI2rR7UCf`)
- Field "Publish Date" (`izEsDHJ7T`). Lists sort by it, newest first.
- Posts: "Zero-downtime Postgres migrations on Kubernetes" (2026-11-18), "Shipping AI features behind a release gate" (2026-10-28), "Alerts that page the right person" (2026-10-07).
- Author: Pouya Vedadiyan, "Founder, Vedison", V-logo avatar. Covers are SVG mockups.
- Lists: home `DDE3MvQuf` (limit 3; items `fulYkgwzZ` height 1fr on desktop/tablet, auto on phone), /blog featured `qLTKNyrDq` (limit 1), /blog list `TkI9uxr2u` (offset 1), detail related `Lv9W4kS93` (filter Title ≠ current).
- **Scheduled posts:** not automated. The user must republish after a post's date. Option offered: a Framer automation that publishes hourly (needs the user's explicit OK) or a Marketplace plugin.

### Careers (`bje4BUk8S`)
- Enum "Status" `XDoCx0WKg`: Open = `zrHANoED5`, Closed = `M4LMbruqO`.
- Software Engineer = **Open**. Project Manager, System Administrator, Application Consultant, Solutions Architect = **Closed**.
- The detail page shows the apply form only when the role is open; otherwise it shows the closed notice `ihLngmULc`.

---

## 5. Forms

| Form | Node | Destination |
|---|---|---|
| Contact (/contact) | `Bv_auqqJ1` (recreated; the old `vXf4qPhIX` had a broken config and was removed) | Email → pouya.vedadiyan@gmail.com, subject "New contact enquiry — Vedison" |
| Careers application | `CwhlQ0WRU` | Email → same address, subject "New job application — Vedison Careers" |

- The email showed as **unverified** in Framer. The user needs to verify it (inbox link or form settings).
- After the custom domain is live, update the contact form email body, which mentions vedison.framer.website.
- Site-wide custom code `DngEOuEXx` ("Form autofill colors", head): CSS that keeps browser-autofilled inputs dark (rgb 16,16,16) with light text.
- **Spam protection pending:** the user wants Cloudflare Turnstile and still needs to provide a **Turnstile Site Key**.

---

## 6. Recent content decisions

- **About intro** (`znrkojA13` + replicas): "Vedison is the engineering studio of Pouya Vedadiyan, a programmer who has spent his whole career shipping production software. Most of our work is written in Go, with C and Zig for low-level, performance-critical code, and C#, Java, and JavaScript (Node.js) when a client's stack calls for them. We build and run the platforms products depend on."
- **Contact page left column:** 3 cards: Free discovery call (compass), Reply within one business day (clock), Open-source Go libraries (code) + "View projects" → /projects.
- **Home "Why Vedison?"** has 6 cards, including "Secure by default". **No separate security section on the home page** (the user rejected it).
- **Services page:** each of the 9 service descriptions now includes a security point (RBAC/signed images, least-privilege IAM/encryption, secure coding/dependency scanning, prompt-injection defenses/data control, role-based access/masked PII/audit logs, security review/patches, priority security fixes, audit trails, threat modeling).
- Home "Open-source libraries" image: Pro badges on protolizer, genql, automapper, vrpc, lokiclient (zenith has none).
- About page profile and activity images regenerated (languages fixed, no 70+/GitHub URL).
- Services page OSS Premium image (`V_e19IZcd`, go.mod list) regenerated: vrpc → zenith v1.0.4.
- Equal-height fixes applied: home blog cards, FAQ cards (desktop 1fr, phone/tablet auto), careers columns.

---

## 7. Open items / waiting on the user

1. **Turnstile Site Key** → add Cloudflare Turnstile to both forms.
2. **Verify form email** in Framer.
3. **Blog auto-publish**: approve an hourly automation or pick a plugin.
4. **Software Engineering card** on /features still says "Go, C#, and TypeScript". Asked whether to change it to the full language list. No answer yet.
5. ~~**Custom domain**~~ **Done**: production is now https://vedison.io. (Original steps: upgrade the plan → Site Settings → Domains → add 2 A records (`@`, IPs shown by Framer) + CNAME `www` → `sites.framer.app` in Namecheap Advanced DNS; remove the parking records; republish. That also removes the "Made in Framer" badge.)
6. The user should confirm the security promises on /features are accurate (e.g. "your data never leaves your control", "priority security fixes and advisories").
7. Publish to make all pending changes live.

---

## 8. Visual system: how to make images that match

All images on the site are **hand-built SVG "UI mockups"**: dark product screens with orange highlights. No photos, no people, no stock illustration, no 3D renders, no gradients except a faint orange glow. The kit (`vedison-image-kit.zip`) has the generator scripts, every live image as an SVG sample, and `reference-sheet.png` showing them all side by side. **Open the reference sheet and copy the nearest existing image before drawing a new one.**

### 8.1 Palette (use only these)

> **Main branch / CMS covers only.** The blue branch uses the blue palette in **section 11**. Use orange only for work on main or for CMS covers until the user approves recolouring them.
| Role | Hex | Framer token |
|---|---|---|
| Page background | `#0C0C0C` | Night Sky – 01 |
| Panel / window | `#111111` | (between 01 and 02) |
| Input / card fill | `#101010` | Night Sky – 02 |
| Inner card | `#141414` / `#181818` | Night Sky – 03 (`#181818`) |
| Raised chip | `#1B1B1B` / `#202020` | Night Sky – 04 / 05 |
| Borders / dividers | `#262626` (panels), `#2C2C2C` (cards), `#3A3A3A` (connector lines) | Night Sky – 04 for site borders |
| Primary text | `#F1F1F1` | Snow White – 01 |
| Secondary text | `#A5A5A5` (site), `#7A7A7A` (labels inside images) | Snow White – 02 |
| Muted / tree glyphs | `#4A4A4A`, `#5A5A5A` | |
| **Accent orange** | `#FF4F00` (site token `#FE4A01`) | Primary – 01 |
| Orange light (values, numbers) | `#FF8A4C` | |
| Orange dark (hover) | `#D94104` | Primary – 02 |
| Success green | `#3DD68C` (or `#22C55E`) | sparingly: "Live", "Passed", "Merged", health bars |

**Highlight rule:** exactly **one** element per image is "hot": orange stroke `#FF4F00` 2–3px + orange fill at **8–12% opacity** + text in `#FF8A4C`. Everything else stays grey. Pills/badges: rounded (rx = half height), fill = colour at 12% opacity, text in full colour.

### 8.2 Typography inside images
- UI text: **Inter** (`font-family="Inter,Arial,sans-serif"`), weight 500 for titles, 600 for big numbers/headings, 400 for body.
- Code, paths, logs, versions: **Menlo,Consolas,monospace**.
- Sizes at 1× in the SVG (e.g. a 700×580 card): label/eyebrow 18–22 grey mono, title 28–32 white Inter 600, row text 20–24, captions 16–20 grey.
- Code syntax colours: keywords `#FF4F00`, strings/function names `#FF8A4C`, comments/punctuation `#7A7A7A`, identifiers `#F1F1F1`.

### 8.3 Anatomy
- **Window/card frame:** a rounded rect (rx 20–24, fill `#111`, stroke `#262626` 2px) inset ~30–56px from the canvas edge, **equal inset on all four sides**. Optional header row: grey mono path/name on the left (e.g. `go.mod`, `infra / prod-eu-west / main.tf`), status pill on the right (e.g. "Live", "Accepted", "Week 3 of 4"), then a 2px `#262626` divider line.
- **Project covers** also have three grey window dots (`#2E2E2E`, r=7) before the file name.
- **Body:** a list, table, code block, timeline, small flow diagram (nodes = rounded rects, connectors = 2–3px lines, curved with `C` paths, the "hot" path orange) or a metric chart.
- **Footer** (optional): divider + one grey line of plain-English takeaway (e.g. "Runbooks live in your repo, not in our heads.").
- Corner radii: windows 20–24, cards 12–18, chips 8–10, pills fully rounded.
- Stroke widths: 2px borders, 3px for the orange "hot" connector.

### 8.4 Canvas sizes by slot (keep these so `height: fit-image` lays out the same)
| Slot | Size (px) | Examples |
|---|---|---|
| Project cover (CMS) | 1200 × 750 | `project-covers/*.svg` (gen: `generators/project-covers/gen.js`) |
| Blog cover (CMS) | 1200 × 750 | `blog-covers/*.svg` (gen: `generators/blog-covers/gen.js`) |
| Small service/feature card | 700 × 580 | adr, deps, latency, logs, release, review, upgrade, upstream |
| Large service section art | 1096 × 878 (also 1096 × 808 / 948) | ai, data, takeover, chat, ticket |
| Hero / cluster | 900 × 815 | cluster |
| Wide strip | 1382 × 442 | method |
| Tall panel | ~920–1100 × 1000–1150 | timeline, health, platform |
| Nav dropdown cards | 542 × 392 (rendered as JPG at 2×) | `generators/menu-cards/*.html` + `render.py` (Playwright, perspective-tilted plate) |
| Author avatar | 96 × 96 | `logo/avatar-96.svg` (V mark on `#1B1B1B`) |

### 8.5 Content rules for images
- Show **realistic but generic** engineering detail: service names like `orders-api`, `payments-api`, `checkout`, clusters `eu-west-1a`, clients `acme-corp`, `northwind`, `globex`. No real client names. No faces (initial avatars like "D", or the orange V for Pouya are fine).
- Project pages show only the 8 current libraries: GenQL, EXQL, Protolizer, Zenith, Vapor, Vedio, AutoMapper, LokiClient. Iceberg, Postrack, Protogenic, Coms are retired. vRPC appears only in the home "Open-source libraries" image (with a Pro badge), at the user's request; ask before adding it anywhere else. The project-covers generator still contains functions for the retired ones; don't use them.
- **No "70+ repos", no "github.com/Vedadiyan"** as a headline, **no C++**. Languages shown must come from: Go, C, Zig, C#, Java, JavaScript/Node.js.
- No fake certifications, logos of real companies, or customer quotes.
- Keep the wording short, in plain English, and consistent with the page copy it sits next to.
- Home "Open-source libraries" image (`o53CTt8bG`) intentionally still lists **vrpc** (user asked to mark vrpc and lokiclient as Pro). About page profile card (`hHYPiaTqo`) languages = Go, C, Zig, C#, Java, Node.js. About page activity card (`AdeghjhvD`) says "vedison / open source" and "8 open-source libraries" (no GitHub URL, no 70+).
- Note: `visible` on the RootNode reports false. When checking whether a node is visible, ignore the RootNode in the ancestor chain.

### 8.6 How to put an image into Framer (proven method)
1. Write the SVG (copy a sample, change content). Keep `width`/`height` attributes on the root `<svg>`.
2. Preview locally (open in a browser, or render to PNG with Playwright) **and look at it** before uploading.
3. Base64-encode it and, **in a single `exec` program**:
   ```js
   const ref = await api.tree.assetReference("data:image/svg+xml;base64," + B64)
   api.tree.patch("<imageNodeId>", { fill: ref })   // image frames use width 1fr, height "fit-image"
   ```
   The asset reference must be created **in the same program** that uses it (stored refs are rejected later).
4. Breakpoint replicas usually inherit the fill. To be safe, find every node whose `fill` equals the old asset string and patch them all (primary + `tablet`/`phone` replicas).
5. For CMS images (project/blog covers), find the image field id in the collection's `variables`, then patch the item: `tree.patch(itemId, { ["$control__" + fieldId]: ref })`. Read the item back to confirm.
6. Screenshot the image node and its section on desktop, tablet and phone.

### 8.7 Site layout conventions (for new sections)
- Sections are full-width bands separated by `-- divider --` frames and 1px `#1B1B1B` (Night Sky – 04) borders; content cards sit in 3-column rows on desktop, stacked on tablet/phone.
- Card padding **65px all sides on desktop/tablet, 24px on phone**. Equal on every side.
- In rows, set card `height: 1fr` and the row `stackAlignment: start` on desktop/tablet so borders line up; set replicas back to `height: auto` on stacked (vertical) breakpoints.
- Text presets: H1 Inter 500 48/56 −0.02em; H2 24/32; H3 20/26; Heading 4 18/22 (`JCvht31h5`); Body M 16/24 grey (`Gzdj_uB3X`); Body XL 18/26; Text XS 14/18; Caption 12/18.
- Icons: use the project's icon component (`zK_tinQJB`) inside a 38px rounded-square "featured-icon" frame with a `#1B1B1B` border. Don't import new icon sets.
- Buttons: orange primary (`#FE4A01`, white text) and dark secondary. Link style preset "Link – 02" for nav-style text links.

---

## 9. Technical gotchas (Framer exec API)

- Text edits: patch the TextRun `v:<replicaPrefix><nodeId>:0:0` for the primary **and each breakpoint replica**. Then check with `getInnerText` per replica.
- Setting `height: "1fr"` on a primary also changes replicas that don't override it. In vertical (phone/tablet) stacks, set the replica explicitly back to `auto`, or the card collapses.
- `tree.duplicate` → the new id is in `renamedIds`. Map children by walking the original and the copy in parallel order.
- Asset references must be created with `assetReference` **in the same program** that uses them.
- CMS filters: `isBefore` with "now" doesn't work. Slug can't be used in `equals` (use Title).
- `flattenComponentInstance` drops variable-bound links. Re-add the links afterwards.
- Icons component `zK_tinQJB` ("Global Components/icons"): set `$control__variant` to the variant id looked up by name (e.g. shield-check, clock-01, compass-01, code-circle-01, book-03, copy-03…).
- Linter warnings like "Component variant does not match its breakpoint" on icons and negative "siblings too close" spacing are pre-existing false positives.
- Creating automations was blocked once by the permission check. It needs the user's explicit consent.

---

## 10. Current project, branches and URLs (as of 2026-11-27)

| Item | Value |
|---|---|
| Project | `FSoDxey3rTuC0e4FGTca` "Vedison (current)". Find it with `list_projects` if unsure. The old `DTeMX2Rh3VNuhT7Uvaac` is archived. |
| Node IDs | The current project is a copy of the old one, so the page/component IDs in sections 3–9 still match (e.g. home `augiA20Il` / `ST5qNPzGj`, footer `hvgDmQ29g`, services `Cf5t0MizS`). **Forms differ**: contact form `uOBHKf9OM`, careers form `NAKmrP_sg` (both recreated, see 12.3). |
| Production | https://vedison.io (custom domain is now live) |
| Branch preview | https://sleepy-narwhal-997656--blue-mh4680dp8.framer.app (the blue work) |
| Branches seen on 2026-11-27 14:10 | `main`, `backup`, `stable`, **`blue-stable` (`xso390xii`)**, `neon-facet` (`rjyt722pi`, based on blue-stable). The original blue branch id `mh4680dp8` is **no longer listed**; the open session was on `blue-stable`, which contains all the blue work below. **Ask the user which branch to continue on before editing.** |

**Branch rules from the user:** all theme work happens on the blue branch; **leave main untouched**; **merge only when explicitly asked**; **never publish** (the user publishes, including branch previews). Branch previews only update after the user republishes them, so "it still looks the same" usually means "not republished yet".

---

## 11. Blue theme (blue branch only)

Black + Framer-style neon blue **#0099FF**. Main still has the orange theme.

### 11.1 Colour tokens
| Token | Id | Value |
|---|---|---|
| Primary – 01 | `a2d04faf-0712-4f33-98a8-79238672ac13` | `#0099FF` |
| Primary – 02 | `7799e443-ba13-4ff8-a9c1-3b6894a5e7fb` | `#0077E6` |
| Primary – Text (links) | `WwxMCtjK1` | `#0099FF` |
| Button – Fill | `UsUAQJYHA` | `#006FD6` (white text, 4.95:1 contrast) |
| Button – Hover | `BETD9FasK` | `#0066CC` |
| Night Sky – 00 | `qbB2HLARh` | `rgb(9,9,9)`: "Why Vedison?" header `XNCKaHlcI` and the home CTA |
| fixed (page bg) | `4f0fe7c2-b2e3-44fa-974f-2d9dc335cd13` | `#0C0C0C` |
| Night Sky – 01 | `c72dfda2-3545-4448-ac69-5d0f7179395f` | `#0C0C0C` |

**Never change the background colours.** The user was very clear: a colour is not a bug. Changing them to #000 to fix a rendering issue was rejected and reverted.

### 11.2 Image palette (SVGs on blue)
- Accent `#0099FF` (Framer stores it as `#09F` inside SVGs, so match both); values/numbers `#AED6FE`; mid `#0375C4`; dim `#015591`; deep `#022F54`.
- Success green (palette option "C", approved): `#56F487`, bar `#266739`, bg `#152D1A`, pale `#BAF6C5`.
- Error red: `#F16F78`, bg `#3A1D1E`.
- Buttons drawn inside images (Approve/Apply): `#006FD6`.
- Neon glow is allowed on image highlights only: SVG filter id `vneon` (feGaussianBlur, `color-interpolation-filters="sRGB"`), on about 13 highlight elements. **No glow on real buttons** (the user rejected it).
- Recreated assets have **transparent canvases** (no background rect).
- Greys, text colours, fonts and layout rules from section 8 are unchanged.

### 11.3 What is blue and what is not
- Blue: all site images, nav dropdown cards (`$control__yK67o8ili` on the nav card instances points to the SVGs: call `AI2bHbI5opWDPAwVjaWNLD5WaI`, whoami `TeSrpACNoUQWn8zAQbBqYjFexRs`, repos `uTcEkvtm6HOvdxBSCThcQwx0Xks`), buttons (`R6RcnXCS2` primary + hover `gKkt9HkLp`, contact `vrrMcnVai`, careers `jBM4vQoPc`, newsletter `ohEUdELqa`), links, button hovers (old hard-coded orange hovers 194,58,4 / 217,65,4 / 219,64,2 were replaced; scan for warm hues after any import).
- Not blue yet: **CMS covers (project + blog)**. "DO NOT CHANGE ANYTHING IN THE CMS" until the user says so.
- Nav "Book a Call" (`ZZZuwZQQo`, text `tDSdKzNgO`): deliberately left **original** (fill token `41f2697d…`, 1px border token `dff34299…`, no hover). The user tried blue fill and blue border and rejected both.
- Social share image: a 1200×630 blue version is in the kit (`generators/blue-theme/social/`), **not uploaded**. Uploading needs an upload route the agent workspace couldn't reach; Framer also needs PNG/JPG for social images.

---

## 12. Changes made on the blue branch (2026-11-26/27)

### 12.1 Home page (`augiA20Il`, container `ST5qNPzGj`)
Section order at the end of the page: … `ExTFamPoa` divider → `Yyo7JTKg8` "Why Vedison?" → `tmtTDXiBe` CTA ("Let's build something that stays up…") → `c7m9Vzbzu` divider → `f6aQmRkqm` **blog section (must stay last)**. The user removed the divider between "Why Vedison?" and the CTA.
- **Blog preview section** `f6aQmRkqm` (added): header `eh93sWfUH` (no fill, title "Latest from the blog" with eyebrow "Blog"), list `kK5mvFHOI` limit 3 sorted by Publish Date (`izEsDHJ7T`) desc, item `EuB9REVuG` space-between, post-info `V91vexKqQ` padding-top 10.
- **CTA, home only:** `tmtTDXiBe` is an instance of the shared component `eEWSU5BO7` (Global Components/section-cta). Two **home-only variants** were added: `ynTPsNXBj` "desktop-solid" and `IL1YuRFtO` "mobile-solid". Home desktop uses desktop-solid; tablet and phone use mobile-solid. Other pages keep the original `desktop`/`mobile` variants (with the blue radial glow).
  - Solid variants: root fill and `trial-cta` fill = Night Sky – 00; `pricing-cta` fill = **null** (see 13.4).
  - desktop-solid is a **3-column grid**: `pricing-cta` spans 2 columns, `trial-cta` 1, so its divider lines up with the column lines of the "Why Vedison?" cards above at any width.
- **"Why Vedison?" animated light:** layer `wJKSLycf4` "bg-light (test)" (absolute, full size, clip) inside card grid `a7E4_Xwyd` (overflow `clip`; originally `visible`). It contains the code component **AnimatedGlow** (`AnimatedGlow.tsx`, instance `Ygfr7CAtG`). The user wants it **animated**. To remove the effect entirely: delete `wJKSLycf4` and set `a7E4_Xwyd` overflow back to `visible`.
- Header `XNCKaHlcI` fill = Night Sky – 00 (the user asked for "a bit darker", then said "too dark"; current value is the accepted one).

### 12.2 Site-wide
- **Footer instances** (`hvgDmQ29g`) on every page: height was a fixed 370px on 10 pages while the content needs ~407px, so the footer spilled below the page. All are now `height: auto` (primary + replicas). This also fixes the footer overlapping content on phone/tablet.
- **Project cards** `l3IB42AZ1`: stackDistribution space-between, no gap; footer `BMgPsc5av` padding-top 44px. (Setting the top block to 1fr collapsed the cards; don't.)
- **Custom code** (Site Settings → Custom Code, parent `customCodeScope`):
  - `DngEOuEXx` "Form autofill colors" (original).
  - `sUBwOtb2D` **"Dark background render fix"**: adds an invisible 1px stripe pattern (0.6% white on alternate rows) as `background-image` on `html, body, #main > div` (the page root). Its `[data-framer-name=…]` selectors match nothing on the published site; they're harmless. Colours are unchanged. Purpose: see 13.1. **Status: waiting for the user to republish and confirm.** If it doesn't help, delete it.
- Code files: `Physics.tsx` (pre-existing), `AnimatedGlow.tsx` (new).

### 12.3 Forms
The original forms couldn't take a destination (broken config). Each was **duplicated** (the copy gets a fresh config), the destination set to **pouya.vedadiyan@gmail.com**, checked on all breakpoints, and the original removed. Contact `uOBHKf9OM`, careers `NAKmrP_sg`. Use `getFormDestinations` / `patchFormDestinations`.

---

## 13. Tricks, caveats and lessons (read before touching anything)

### 13.1 Dark-background bands and the "black strip" (unresolved as of writing)
Symptom on the user's screens (Mac, and also a different logged-out PC; Safari, Chrome, Opera, Framer preview): large dark areas show **lighter and darker bands** that move while scrolling, and a darker ~15–18px strip under the footer at the bottom of some pages (e.g. /features, /oss-premium).
- **It does not appear in any screenshot the agent can take inside the page**: Framer `tree.screenshot`, `api.screenshot(url)`, or the Claude built-in browser. Those all render one flat image. Only a capture of the real screen shows it. To see what the user sees, use computer use on their Safari/Chrome/Opera. Browsers are **read-only** there: the user has to navigate and scroll, and you take `computer_app_screenshot`.
- Verified **not** the cause: the page DOM. scrollHeight equals the page root height at 9 widths from 1200 to 1920; nothing sits below the footer; no horizontal overflow; no overlay elements.
- Causes found and fixed so far:
  1. Animated lights using Framer `loopEffect` (transform/scale) → separate GPU layers → banding. Replaced with **AnimatedGlow**, which animates `background-position`/`background-size` (repaint only, no transform layers) and respects `prefers-reduced-motion`. Don't go back to loopEffect for big glows.
  2. Footer fixed height 370px overflowing the page → lighter region under the page. All footers are now auto.
  3. In Safari a gradient fill inherited by a variant (`radial-gradient(9,9,9 → 9,9,9)`) drew darker than the same solid colour. Fixed by setting that layer's fill to null and letting the solid parent show through.
- Current theory for what remains: browsers on macOS hand large *flat* single-colour areas to the OS as solid-colour layers, which come out a shade different from textured areas. The **"Dark background render fix"** snippet (12.2) is the attempted fix. Next steps if it fails: get a real-screen screenshot from the user, compare with the live main site (vedison.io/features) at the same scroll position, and bisect the blue-branch changes.
- Things that made the user angry here (don't repeat): blaming the browser or the display, "it's Framer's toolbar", "it's cached", asking them to run console code, and **changing colours**. Take the user's observation as fact and fix it on the site.

### 13.2 Framer exec API: correct call shapes
- `tree.insert(type, tempId, { parent, ...attrs })`. The real id comes back in `renamedIds`. Example: `tree.insert("FrameNode", "x", { parent: "ST5qNPzGj", ... })`.
- `tree.patch(id, attrs)`: one node per call (an array is rejected).
- `tree.move(id, parentId, index)`.
- `tree.duplicate(id, tempNewId)`. Duplicating a **component variant** inside a component creates a new variant (then rename it, give it a canvas position, set instances with `$control__variant: "<variantId>"` per breakpoint replica).
- `tree.remove(id)`. `tree.get(id)` is synchronous. `tree.getNodesOfTypes("ComponentInstanceNode")` takes a string. `tree.getRect` often returns unmeasured 200×200 rects; use screenshots instead.
- Tokens are nodes: `tree.get("<tokenId>")` → `{ name, light }`; patch `{ light: "rgb(…)" }`.
- Custom code: `tree.insert("CustomCodeNode", id, { parent: "customCodeScope", name, placement: "headEnd", loadMode: "once", pageIds: [], code })`.
- Code components: `api.files.create(path, src)` / `write` / `read`. The result lists the component id (`codeFile/…:default`) and TypeScript diagnostics. Fix TS errors (e.g. type style objects as `CSSProperties` from react). Insert with `tree.insert("ComponentInstanceNode", id, { parent, component: "<codeFile id>", … })`.
- Publishing info: `api.publishing.status()` (read only). **Never call publish.**
- Branches: `tree.listBranches()`, `tree.getActiveBranch()`; `switchBranch` exists. Always confirm the active branch first.
- `api.store` / `api.load` values can vanish between programs. Re-read state from the tree instead.

### 13.3 Breakpoints and replicas
- Replica ids are `<prefix><primaryId>`. Prefixes (tablet, phone): Home `X6BV_pS0L`, `j7elMKdVR`; Services `ONaprs0Tt`, `pPpCTMhA7`; About `RwIqTaJgi`, `UpziHveKr`; OSS Premium `zgiVE24w0`, `d0ozUO44t`; Contact `VVQY0ck2Z`, `u_BeAraqX`; Careers detail `AWFDogXME`, `E7_QYNxO3`; Projects `dKf1gHaUm`, `hW7elGne5`.
- Inserting/moving on the primary propagates to replicas. Always verify the order on all three.
- Absolutely positioned nodes need **px pins**; % pins are rejected.
- In a horizontal stack, `2fr`/`1fr` widths do **not** split proportionally when content has a min width. Use a **grid** with `gridColumnCount` + `gridItemColumnSpan` for exact alignment.

### 13.4 Variants and gradients
- Framer interpolates fills between variants. If the base variant has a gradient and another variant sets a solid colour, the live page renders a *gradient of that colour*, which Safari draws darker than a flat fill. For "solid" variants, set the gradient layer's fill to **null** and put the solid colour on the parent.
- Shared components (CTA, footer, nav) are used on many pages. For a page-only change, add a variant and switch only that page's instances. Don't edit the shared variant.

### 13.5 Assets and network
- The agent workspace **cannot reach** framerusercontent.com or mcp.framer.com (403), so curl uploads fail. Upload via `assetReference("data:image/svg+xml;base64,…")` inside `exec`, in the **same program** that uses it. Large PNGs are impractical this way, so the nav cards were rebuilt as SVG.
- To read a live SVG, `fetch()` it **inside exec** (not from the shell).
- Framer shortens colours inside SVGs (`#0099FF` → `#09F`). Regexes must match both.
- WebFetch can read the branch preview URL; the shell can't.

### 13.6 Verification workflow the user expects
- After every change: screenshots of desktop, tablet and phone. Check alignment, equal margins on all sides, overflow, borders.
- Linter false positives (ignore): "Ground nodes overlap" (unmeasured rects), icon "variant does not match breakpoint", negative "siblings too close" spacing, clipping warnings on the intentional light layer.
- For anything about how the live page *looks* (colours, banding, gaps), framer screenshots are not enough. Check the real screen via computer use (13.1).

### 13.7 Computer use on the user's Mac (setup that worked)
1. Claude desktop → Settings → **Capabilities** (or Settings → System, under "This computer") → **Enable computer use** on. Restart Claude (Cmd+Q).
2. macOS: Privacy & Security → **Screen & System Audio Recording** → add Claude (+) and turn it on; **Accessibility** → add Claude and turn it on. The quickest way to open the Accessibility pane is Terminal: `open "x-apple.systempreferences:com.apple.preference.security?Privacy_Accessibility"` (pasting it in Safari's address bar sends it to Google).
3. Then `computer_resolve_access` → `computer_request_access`. Browsers are granted **read-only** (screenshots only).

### 13.8 Working with this user
- Do exactly what's asked; no extras; ask before anything irreversible (publish, merge, CMS, colours).
- When they report a visual bug, believe it; don't argue about the cause. Reproduce it on their screen, fix it, and keep the design (colours, layout) unchanged unless they ask.
- Keep reports short: what changed, where, what's pending; say "blue branch only, main untouched, nothing published".

---

## 14. Open items (as of 2026-11-27)

1. **Dark-background banding / strip under the footer** (13.1): waiting for the user to republish and check the "Dark background render fix". Not confirmed fixed.
2. **Which branch to continue on**: `blue-stable` vs `neon-facet` (the old blue id `mh4680dp8` is gone). Ask.
3. **CMS covers** (projects + blog) are still orange. Recolour only after explicit approval.
4. **Social share image**: blue version ready (kit), not uploaded.
5. **Merge blue → main**: only when the user explicitly asks.
6. Still open from section 7: Turnstile site key, form email verification, blog auto-publish, Software Engineering card languages, security claims on /features.
