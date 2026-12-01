# Vedison Framer site: handoff for a new chat

Attach this file **and `vedison-image-kit.zip`** at the start of the new chat and say: "Continue working on my Framer site using this handoff. Use the image kit for any new images."

For the **hero nebula animation** or the light-mode **Day Sky**, also attach **`vedison-nebula-animation.zip`**. Sections 15, 17.4 and **19** and `nebula/README.md` explain them. **The nebula is now a code component (`NebulaCanvas.tsx`), not a Framer shader (section 19).**

For anything to do with **light mode**, read **section 17** and `generators/light-theme/README.md` in the image kit.

There is one **optional feature that is NOT on main**: a sliding client-logo strip in the home hero, on branch **trusted-by-stripe**. Read **section 18** before touching the hero. The files are in `vedison-nebula-animation.zip` → `nebula/optional-logo-strip/`.

> **This file describes the `main` branch only, as checked on 2026-11-29 (after the light-theme branches were merged: light mode, theme toggle, light CMS/nav images, Day Sky hero, dark-as-default; updated after the sunbeam branch vivid-dune was merged; **updated 2026-11-30 after the nebula rebuild (branch nebula-rebuild) and the ring-contrast follow-up (branch nebula-contrast) were merged: the hero nebula is now the code component `NebulaCanvas.tsx`, section 19**; re-checked 2026-12-01: main had 0 unpublished changes).** Section 18 is the one exception: it describes an optional feature on a branch, not main. Every node id, colour and setting below was read from main. Ignore any other branch you see in the project; they are old backups or experiments. Start new work from main (section 9).

---

## 1. Project

| Item | Value |
|---|---|
| Owner | Pouya Vedadiyan (GitHub: Vedadiyan), born 1987 |
| Business | Vedison: engineering studio (platform, cloud, software, AI, data engineering, support, OSS Premium) |
| Framer project ID | **`FSoDxey3rTuC0e4FGTca`** ("Vedison (current)"). The older project `DTeMX2Rh3VNuhT7Uvaac` is archived; never use it. |
| Live URL | https://vedison.io (custom domain, production) |
| Form email | pouya.vedadiyan@gmail.com |
| Publishing | The user publishes manually. Never publish. |

Open with Framer `open_project` → `FSoDxey3rTuC0e4FGTca`. Session handles expire, so get a new one.

---

## 2. Standing rules from the user (follow strictly)

1. **Left, right, top and bottom margins must always be equal.** Cards and sections use the same padding on every side (65px on desktop, 24px on phone for most cards).
2. **Do proper checks. "I should not find your mistakes."** After every change, take screenshots of **desktop, tablet and phone**. Check alignment, overflow, equal card heights and borders.
3. **No duplicated pages or content.**
4. **No human photos.** Use designed mockups (SVG) in the blue palette instead, with a light copy for light mode (17.5).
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
- Position **relative (not sticky)**, no code override, fill = Night Sky – 01 token. The user does **not** want a sticky, hide-on-scroll, floating or darker nav, and does not want a darker footer.
- Desktop links group `UBLWOk2fY`: `Z83lw87PG` "Navigation/nav-link-dropdown-01" (Services ▾) and `OaMuB_eEu` "nav-link-dropdown-02" (Company ▾) open their menus through a RelativeOverlay; then Projects, Careers, Blog.
- Desktop nav items were **detached (flattened)** to fix a background glitch on hover. **Do not turn them back into component variants.** Hover is done with the CSS link style preset **"Link – 02" (`zWSh9XRYy`)**.
- Desktop order: Services ▾, Company ▾ (Contact, About, FAQs), Projects, Careers, Blog. Then the "Book a Call" button → /contact.
- Mobile menu: Services, OSS Premium, Projects, Careers, Plans, About, Blog; small links Contact, FAQs.

### Footer (`hvgDmQ29g`)
- Vedison column: Services, Projects, Blog, About, Careers, Plans, Contact, FAQs.
- Open Source column: All projects, Protolizer, GenQL, AutoMapper, Vedio, LokiClient (all → /projects).
- GitHub icon `X8i4JxoP2` → https://github.com/Vedadiyan (new tab). X icon removed.

---

## 4. CMS collections

> **The live pages use the blue copies:** **Projects (Blue) `C4DdF9a_d`** (grid `TwjC4XBc0`) and **Blog (Blue) `sG_dfNosb`** (home `kK5mvFHOI`, /blog `d7xGdv2AO` and `SUelrz_qF`, detail page `/blog/:sG_dfNosb` related list `Lv9W4kS93`). Only these two have the light-mode fields (17.5). The original **Projects `ceriuzlSV`** and **Blog `FI2rR7UCf`** are older copies (Blog is still served at `/blog-legacy`); content notes below apply to both, but node and field ids below were read from the originals, so check ids on the Blue collections before using them. Checked 2026-11-29.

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
| Contact (/contact) | `uOBHKf9OM` "Contact form" | Email → pouya.vedadiyan@gmail.com, subject "New contact enquiry — Vedison" |
| Careers application | `NAKmrP_sg` "role-apply-form" | Email → same address, subject "New job application — Vedison Careers" |

- The email showed as **unverified** in Framer. The user needs to verify it (inbox link or form settings).
- Both forms were recreated by duplicating the originals (the originals had a broken config that wouldn't take a destination). Use `getFormDestinations` / `patchFormDestinations`.
- Check whether the contact form email body still mentions vedison.framer.website; it should say vedison.io.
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

## 7. Visual system: how to make images that match

All images on the site are **hand-built SVG "UI mockups"**: dark product screens with one highlighted element (blue on the site, orange on the CMS covers). No photos, no people, no stock illustration, no 3D renders or perspective tilts, no gradients except a faint orange glow. The kit (`vedison-image-kit.zip`) has the generator scripts, every live image as an SVG sample, and `reference-sheet.png` showing them all side by side. **Open the reference sheet and copy the nearest existing image before drawing a new one.**

### 7.1 Palette (use only these)

> **The site is now blue (section 10).** This orange palette applies only to the **CMS covers** (projects + blog), which are still orange. For everything else use section 10; greys, fonts and layout rules below still apply.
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

### 7.2 Typography inside images
- UI text: **Inter** (`font-family="Inter,Arial,sans-serif"`), weight 500 for titles, 600 for big numbers/headings, 400 for body.
- Code, paths, logs, versions: **Menlo,Consolas,monospace**.
- Sizes at 1× in the SVG (e.g. a 700×580 card): label/eyebrow 18–22 grey mono, title 28–32 white Inter 600, row text 20–24, captions 16–20 grey.
- Code syntax colours: keywords `#FF4F00`, strings/function names `#FF8A4C`, comments/punctuation `#7A7A7A`, identifiers `#F1F1F1`.

### 7.3 Anatomy
- **Window/card frame:** a rounded rect (rx 20–24, fill `#111`, stroke `#262626` 2px) inset ~30–56px from the canvas edge, **equal inset on all four sides**. Optional header row: grey mono path/name on the left (e.g. `go.mod`, `infra / prod-eu-west / main.tf`), status pill on the right (e.g. "Live", "Accepted", "Week 3 of 4"), then a 2px `#262626` divider line.
- **Project covers** also have three grey window dots (`#2E2E2E`, r=7) before the file name.
- **Body:** a list, table, code block, timeline, small flow diagram (nodes = rounded rects, connectors = 2–3px lines, curved with `C` paths, the "hot" path orange) or a metric chart.
- **Footer** (optional): divider + one grey line of plain-English takeaway (e.g. "Runbooks live in your repo, not in our heads.").
- Corner radii: windows 20–24, cards 12–18, chips 8–10, pills fully rounded.
- Stroke widths: 2px borders, 3px for the orange "hot" connector.

### 7.4 Canvas sizes by slot (keep these so `height: fit-image` lays out the same)
| Slot | Size (px) | Examples |
|---|---|---|
| Project cover (CMS) | 1200 × 750 | `project-covers/*.svg` (gen: `generators/project-covers/gen.js`) |
| Blog cover (CMS) | 1200 × 750 | `blog-covers/*.svg` (gen: `generators/blog-covers/gen.js`) |
| Small service/feature card | 700 × 580 | adr, deps, latency, logs, release, review, upgrade, upstream |
| Large service section art | 1096 × 878 (also 1096 × 808 / 948) | ai, data, takeover, chat, ticket |
| Hero / cluster | 900 × 815 | cluster |
| Wide strip | 1382 × 442 | method |
| Tall panel | ~920–1100 × 1000–1150 | timeline, health, platform |
| Nav dropdown cards | 542 × 392 | Live: blue transparent SVGs in `generators/blue-theme/nav-cards/`. (The old orange HTML/Playwright versions in `generators/menu-cards/` used a tilted plate; **no tilt/3D any more**.) |
| Author avatar | 96 × 96 | `logo/avatar-96.svg` (V mark on `#1B1B1B`) |

### 7.5 Content rules for images
- Show **realistic but generic** engineering detail: service names like `orders-api`, `payments-api`, `checkout`, clusters `eu-west-1a`, clients `acme-corp`, `northwind`, `globex`. No real client names. No faces (initial avatars like "D", or the orange V for Pouya are fine).
- Project pages show only the 8 current libraries: GenQL, EXQL, Protolizer, Zenith, Vapor, Vedio, AutoMapper, LokiClient. Iceberg, Postrack, Protogenic, Coms are retired. vRPC appears only in the home "Open-source libraries" image (with a Pro badge), at the user's request; ask before adding it anywhere else. The project-covers generator still contains functions for the retired ones; don't use them.
- **No "70+ repos", no "github.com/Vedadiyan"** as a headline, **no C++**. Languages shown must come from: Go, C, Zig, C#, Java, JavaScript/Node.js.
- No fake certifications, logos of real companies, or customer quotes.
- Keep the wording short, in plain English, and consistent with the page copy it sits next to.
- Home "Open-source libraries" image (`o53CTt8bG`) intentionally still lists **vrpc** (user asked to mark vrpc and lokiclient as Pro). About page profile card (`hHYPiaTqo`) languages = Go, C, Zig, C#, Java, Node.js. About page activity card (`AdeghjhvD`) says "vedison / open source" and "8 open-source libraries" (no GitHub URL, no 70+).
- Note: `visible` on the RootNode reports false. When checking whether a node is visible, ignore the RootNode in the ancestor chain.

### 7.6 How to put an image into Framer (proven method)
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

### 7.7 Site layout conventions (for new sections)
- Sections are full-width bands separated by `-- divider --` frames and 1px `#1B1B1B` (Night Sky – 04) borders; content cards sit in 3-column rows on desktop, stacked on tablet/phone.
- Card padding **65px all sides on desktop/tablet, 24px on phone**. Equal on every side.
- In rows, set card `height: 1fr` and the row `stackAlignment: start` on desktop/tablet so borders line up; set replicas back to `height: auto` on stacked (vertical) breakpoints.
- Text presets: H1 Inter 500 48/56 −0.02em; H2 24/32; H3 20/26; Heading 4 18/22 (`JCvht31h5`); Body M 16/24 grey (`Gzdj_uB3X`); Body XL 18/26; Text XS 14/18; Caption 12/18.
- Icons: use the project's icon component (`zK_tinQJB`) inside a 38px rounded-square "featured-icon" frame with a `#1B1B1B` border. Don't import new icon sets.
- Buttons: orange primary (`#FE4A01`, white text) and dark secondary. Link style preset "Link – 02" for nav-style text links.

---

## 8. Technical gotchas (Framer exec API)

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

## 9. Working rules for branches

- Work happens on a **new branch made from main**: `tree.createBranch({ baseId: "main" })`, then `switchBranch`. **Don't edit, merge or delete any other branch.** If unsure, ask the user which branch to use.
- **Merge only when the user explicitly asks. Never publish** (the user publishes, including branch previews; a preview only updates after the user republishes it).
- The exec session can silently fall back to `main` between programs. **Start every editing program with** `if (tree.getActiveBranch().id !== "<yourBranchId>") return "wrong branch"`.
- Open a second session for read-only lookups on main if you need to compare.
- `api.publishing.status()` (read only) shows pending changes.
- On 2026-11-30 the branches on the project were main, **trusted-by-stripe** (optional logo strip, unmerged, section 18) and old backups (backup, stable, backup-2 … backup-6, blue). All other feature branches (coral-foil, azure-river, muted-tide, vivid-dune) are merged and gone; the user deleted the failed logo-strip attempts (vivid-isle, bold-dune, electric-dune).
- `getBranchChanges()` lists pages, components and so on, but **not code-file edits** (an edited `NebulaLite.ts` on trusted-by-stripe did not appear). Check a code file on main by reading it and hashing it, not from the change list.

---

## 10. Blue theme (live on main)

Black + Framer-style neon blue **#0099FF**. This is the **dark** theme, which is the default. Light-mode values for every token are in section 17.2.

### 10.1 Colour tokens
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

### 10.2 Image palette (SVGs on blue)
- Accent `#0099FF` (Framer stores it as `#09F` inside SVGs, so match both); values/numbers `#AED6FE`; mid `#0375C4`; dim `#015591`; deep `#022F54`.
- Success green (palette option "C", approved): `#56F487`, bar `#266739`, bg `#152D1A`, pale `#BAF6C5`.
- Error red: `#F16F78`, bg `#3A1D1E`.
- Buttons drawn inside images (Approve/Apply): `#006FD6`.
- Neon glow is allowed on image highlights only: SVG filter id `vneon` (feGaussianBlur, `color-interpolation-filters="sRGB"`), on about 13 highlight elements. **No glow on real buttons** (the user rejected it).
- Recreated assets have **transparent canvases** (no background rect).
- Greys, text colours, fonts and layout rules from section 7 are unchanged.

### 10.3 What is blue and what is not
- Blue: all site images, nav dropdown cards (`$control__yK67o8ili` on the nav card instances points to the SVGs: call `AI2bHbI5opWDPAwVjaWNLD5WaI`, whoami `TeSrpACNoUQWn8zAQbBqYjFexRs`, repos `uTcEkvtm6HOvdxBSCThcQwx0Xks`), buttons (`R6RcnXCS2` primary + hover `gKkt9HkLp`, contact `vrrMcnVai`, careers `jBM4vQoPc`, newsletter `ohEUdELqa`), links, button hovers (old hard-coded orange hovers 194,58,4 / 217,65,4 / 219,64,2 were replaced; scan for warm hues after any import).
- CMS covers (project + blog) are blue too (checked 2026-11-29: `#09F` / `#AED6FE` inside the SVGs). Each has a light copy in a separate "(light mode)" CMS field (17.5). **Don't change the CMS without the user's approval.** The user approved only the non-destructive light fields.
- Nav "Book a Call" (`ZZZuwZQQo`, text `tDSdKzNgO`): deliberately left **original** (fill token `41f2697d…`, 1px border token `dff34299…`, no hover). The user tried blue fill and blue border and rejected both.
- Social share image: a 1200×630 blue version is in the kit (`generators/blue-theme/social/`), **not uploaded** yet. Uploading needs an upload route the agent workspace couldn't reach; Framer also needs PNG/JPG for social images.

---

## 11. Page details on main

### 11.1 Home page (`augiA20Il`, container `ST5qNPzGj`)
Section order at the end of the page: … `ExTFamPoa` divider → `Yyo7JTKg8` "Why Vedison?" → `tmtTDXiBe` CTA ("Let's build something that stays up…") → `c7m9Vzbzu` divider → `f6aQmRkqm` **blog section (must stay last)**. The user removed the divider between "Why Vedison?" and the CTA.
- **Blog preview section** `f6aQmRkqm` (added): header `eh93sWfUH` (no fill, title "Latest from the blog" with eyebrow "Blog"), list `kK5mvFHOI` limit 3 sorted by Publish Date (`izEsDHJ7T`) desc, item `EuB9REVuG` space-between, post-info `V91vexKqQ` padding-top 10.
- **CTA, home only:** `tmtTDXiBe` is an instance of the shared component `eEWSU5BO7` (Global Components/section-cta). Two **home-only variants** were added: `ynTPsNXBj` "desktop-solid" and `IL1YuRFtO` "mobile-solid". Home desktop uses desktop-solid; tablet and phone use mobile-solid. Other pages keep the original `desktop`/`mobile` variants (with the blue radial glow).
  - Solid variants: root fill and `trial-cta` fill = Night Sky – 00; `pricing-cta` fill = **null** (see 12.4).
  - desktop-solid is a **3-column grid**: `pricing-cta` spans 2 columns, `trial-cta` 1, so its divider lines up with the column lines of the "Why Vedison?" cards above at any width.
- **"Why Vedison?" animated light:** layer `wJKSLycf4` "bg-light (test)" (absolute, full size, clip) inside card grid `a7E4_Xwyd` (overflow `clip`; originally `visible`). It contains the code component **AnimatedGlow** (`AnimatedGlow.tsx`, instance `Ygfr7CAtG`). The user wants it **animated**. To remove the effect entirely: delete `wJKSLycf4` and set `a7E4_Xwyd` overflow back to `visible`.
- Header `XNCKaHlcI` fill = Night Sky – 00 (the user asked for "a bit darker", then said "too dark"; current value is the accepted one).

### 11.2 Site-wide
- **Footer instances** (`hvgDmQ29g`) on every page: height was a fixed 370px on 10 pages while the content needs ~407px, so the footer spilled below the page. All are now `height: auto` (primary + replicas). This also fixes the footer overlapping content on phone/tablet.
- **Project cards** `l3IB42AZ1`: stackDistribution space-between, no gap; footer `BMgPsc5av` padding-top 44px. (Setting the top block to 1fr collapsed the cards; don't.)
- **Custom code** (Site Settings → Custom Code, parent `customCodeScope`):
  - `DngEOuEXx` "Form autofill colors" (original).
  - `qiRgJX4nS` "Preload dark background" and `NhMvqT7hM` "Page loader": the loading screen (11.5).
  - `sUBwOtb2D` **"Dark background render fix"**: adds an invisible 1px stripe pattern (0.6% white on alternate rows) as `background-image` on `html, body, #main > div` (the page root). Its `[data-framer-name=…]` selectors match nothing on the published site; they're harmless. Colours are unchanged. Purpose: see 12.1. **Status: waiting for the user to republish and confirm.** If it doesn't help, delete it.
- `F9TTM8TSC` **"Theme toggle (manual light/dark)"** (headStart): theme script and all light/dark token CSS (17.1).
- Code files: `Physics.tsx` (falling-shapes component, instance `hRtL5FOZ4` in section-features-02), `AnimatedGlow.tsx`, `ThemeToggle.tsx`, `LightModeImage.tsx`, **`NebulaCanvas.tsx` (the hero nebula, section 19)**. Shaders: `DaySky.ts` (live), `NebulaLite.ts` (**no longer used on the hero**; kept as the source of the maths), plus `SunLite.ts` (old, unused). Delete unused files only if the user agrees.

### 11.3 Forms
The original forms couldn't take a destination (broken config). Each was **duplicated** (the copy gets a fresh config), the destination set to **pouya.vedadiyan@gmail.com**, checked on all breakpoints, and the original removed. Contact `uOBHKf9OM`, careers `NAKmrP_sg`. Use `getFormDestinations` / `patchFormDestinations`.

### 11.4 Hero nebula animation (replaced the blue star)
- Shown only in dark mode (it has elementId `vd-nebula`; the theme CSS hides it in light mode, where the Day Sky shows instead, 17.4).
- Layer `d0Beaqvsf` "star-clip" inside `WbTF53cgn` hero-section: absolute, centred (`centerAnchorX/Y` 50%), 856×513, **overflow hidden**, zIndex 0. Replicas `X6BV_pS0Ld0Beaqvsf`, `j7elMKdVRd0Beaqvsf`.
- **blendingMode `normal`** on the clip and all replicas (it was `lighten` before 2026-11-30; don't bring that back).
- Its only child is now the **code component instance `h1zKJ1bY4` "nebula"** (component `codeFile/sU6wYlJ:default`, file **`NebulaCanvas.tsx`**), absolute, left/top 0, width/height 100%. Replicas `X6BV_pS0Lh1zKJ1bY4` (tablet), `j7elMKdVRh1zKJ1bY4` (phone).
- Before 2026-11-30 the child was ShaderNode `RcZDbiUrv` (`NebulaLite.ts`, `shader/iu4sWuP:default`). It was **removed** because Safari and Firefox rendered it with a darker box and a flat blue glow. See section 19.
- The old star children (`cCyaWr08D` star-halo, `w41QhmrzD`, `WAWvKQkNY`, `enRAUS5fd` and the flame PNGs) were **removed**.
- The look: a glowing blue core near the top right, tilted rings around it that **rotate in alternating directions**, and a vapor column rising from the core. It is **pure GLSL code**. The user forbade any pre-made image for this ("Must be pure JS/CSS"). The reference image was used only to fit numbers.
- Instance control values (on `h1zKJ1bY4`, same as the old shader): **speed 1.5, spin 1.25** (raised on 2026-11-29 so the motion is noticeable; 2.2 was "too fast"), detail 1, **streaks 0**, vapor 1, brightness 1, **offsetX 0.22, offsetY 0.05** (moves the core up-right, away from the hero text), zoom 1, edge 0.72, background `#0C0C0C`.
- Full details, data and tools: **sections 15 and 19** and `nebula/README.md`, `nebula/canvas/README.md`.

### 11.5 Page loader (no white flash while loading)
Two site-wide CustomCodeNodes (`pageIds: []`, `loadMode: "once"`). Full code is in section 16. In light mode the theme CSS turns the loader background white (17.1).
- `qiRgJX4nS` "Preload dark background" (headStart): sets `html, body` to `#0C0C0C` with `color-scheme: dark`, and styles `#vd-loader` (fixed, full screen, `#0C0C0C`, top z-index, 0.45s fade). The spinner `.vd-ring` is a 36px ring, track `rgba(0,119,230,0.18)`, top `#0077E6`, 0.8s spin (2s with reduced motion).
- `NhMvqT7hM` "Page loader" (bodyStart): the `#vd-loader` div plus a script that adds `vd-done` on `window.load` (or right away if already loaded), with a 6s fallback, then removes the element after 600ms.

### 11.6 Nav dropdown hover colour
- Component `zgdtqOSfU` "Navigation/nav-menu": hover background layer `XvXbkRzpT` fill changed from token `41f2697d…` to **`rgba(0, 153, 255, 0.05)`**. The hover variant replica `HEHxRd8KkXvXbkRzpT` has the same fill.
- This is the same colour as the blog card hover (`EuB9REVuG` hoverEffect `backgroundColor rgba(0,153,255,0.05)`), as the user asked.
- A canvas overlap warning between variants `qLA3GcYeq` and `HEHxRd8Kk` was already there; left alone.

---

## 12. Tricks, caveats and lessons (read before touching anything)

### 12.1 Dark-background bands and the "black strip" (not confirmed fixed)
Symptom on the user's screens (Mac, and also a different logged-out PC; Safari, Chrome, Opera, Framer preview): large dark areas show **lighter and darker bands** that move while scrolling, and a darker ~15–18px strip under the footer at the bottom of some pages (e.g. /features, /oss-premium).
- **It does not appear in any screenshot the agent can take inside the page**: Framer `tree.screenshot`, `api.screenshot(url)`, or the Claude built-in browser. Those all render one flat image. Only a capture of the real screen shows it. To see what the user sees, use computer use on their Safari/Chrome/Opera. Browsers are **read-only** there: the user has to navigate and scroll, and you take `computer_app_screenshot`.
- Verified **not** the cause: the page DOM. scrollHeight equals the page root height at 9 widths from 1200 to 1920; nothing sits below the footer; no horizontal overflow; no overlay elements.
- Causes found and fixed so far:
  1. Animated lights using Framer `loopEffect` (transform/scale) → separate GPU layers → banding. Replaced with **AnimatedGlow**, which animates `background-position`/`background-size` (repaint only, no transform layers) and respects `prefers-reduced-motion`. Don't go back to loopEffect for big glows.
  2. Footer fixed height 370px overflowing the page → lighter region under the page. All footers are now auto.
  3. In Safari a gradient fill inherited by a variant (`radial-gradient(9,9,9 → 9,9,9)`) drew darker than the same solid colour. Fixed by setting that layer's fill to null and letting the solid parent show through.
- Current theory for what remains: browsers on macOS hand large *flat* single-colour areas to the OS as solid-colour layers, which come out a shade different from textured areas. The **"Dark background render fix"** snippet (11.2) is the attempted fix. Next steps if it fails: get a real-screen screenshot from the user, compare with the live main site (vedison.io/features) at the same scroll position, and bisect recent changes on a branch.
- Things that made the user angry here (don't repeat): blaming the browser or the display, "it's Framer's toolbar", "it's cached", asking them to run console code, and **changing colours**. Take the user's observation as fact and fix it on the site.

### 12.2 Framer exec API: correct call shapes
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
- `tree.createComponentFromFrame` **drops RelativeOverlay children** (e.g. nav dropdown menus). Move overlay content out first, or don't componentise.
- Fixed positioning is only allowed on direct children of a page breakpoint. `translateY`/`pointerEvents` can't be set on a variant root. `fr` widths only work on children of stacks/grids. Border radius is `radius`, not `borderRadius`.
- Screenshots: `api.tree.screenshot(nodeId)` for a node; `api.screenshot("https://…", { viewport: { width: 1440, height: 900 } })` for any URL (full page). The shell can't download them, but the image is saved locally in the tool-results folder; crop it with PIL to inspect details.

### 12.3 Breakpoints and replicas
- Replica ids are `<prefix><primaryId>`. Prefixes (tablet, phone): Home `X6BV_pS0L`, `j7elMKdVR`; Services `ONaprs0Tt`, `pPpCTMhA7`; About `RwIqTaJgi`, `UpziHveKr`; OSS Premium `zgiVE24w0`, `d0ozUO44t`; Contact `VVQY0ck2Z`, `u_BeAraqX`; Careers detail `AWFDogXME`, `E7_QYNxO3`; Projects `dKf1gHaUm`, `hW7elGne5`.
- Inserting/moving on the primary propagates to replicas. Always verify the order on all three.
- Absolutely positioned nodes need **px pins**; % pins are rejected.
- In a horizontal stack, `2fr`/`1fr` widths do **not** split proportionally when content has a min width. Use a **grid** with `gridColumnCount` + `gridItemColumnSpan` for exact alignment.

### 12.4 Variants and gradients
- Framer interpolates fills between variants. If the base variant has a gradient and another variant sets a solid colour, the live page renders a *gradient of that colour*, which Safari draws darker than a flat fill. For "solid" variants, set the gradient layer's fill to **null** and put the solid colour on the parent.
- Shared components (CTA, footer, nav) are used on many pages. For a page-only change, add a variant and switch only that page's instances. Don't edit the shared variant.

### 12.5 Assets and network
- The agent workspace **cannot reach** framerusercontent.com or mcp.framer.com (403), so curl uploads fail. Upload via `assetReference("data:image/svg+xml;base64,…")` inside `exec`, in the **same program** that uses it. Large PNGs are impractical this way, so the nav cards were rebuilt as SVG.
- To read a live SVG, `fetch()` it **inside exec** (not from the shell).
- Framer shortens colours inside SVGs (`#0099FF` → `#09F`). Regexes must match both.
- WebFetch can read the branch preview URL; the shell can't.

### 12.6 Verification workflow the user expects
- After every change: screenshots of desktop, tablet and phone. Check alignment, equal margins on all sides, overflow, borders.
- Linter false positives (ignore): "Ground nodes overlap" (unmeasured rects), icon "variant does not match breakpoint", negative "siblings too close" spacing, clipping warnings on the intentional light layer.
- For anything about how the live page *looks* (colours, banding, gaps), framer screenshots are not enough. Check the real screen via computer use (12.1).

### 12.7 Computer use on the user's Mac (setup that worked)
1. Claude desktop → Settings → **Capabilities** (or Settings → System, under "This computer") → **Enable computer use** on. Restart Claude (Cmd+Q).
2. macOS: Privacy & Security → **Screen & System Audio Recording** → add Claude (+) and turn it on; **Accessibility** → add Claude and turn it on. The quickest way to open the Accessibility pane is Terminal: `open "x-apple.systempreferences:com.apple.preference.security?Privacy_Accessibility"` (pasting it in Safari's address bar sends it to Google).
3. Then `computer_resolve_access` → `computer_request_access`. Browsers are granted **read-only** (screenshots only).

### 12.8 Working with this user
- Do exactly what's asked; no extras; ask before anything irreversible (publish, merge, CMS, colours).
- When they report a visual bug, believe it; don't argue about the cause. Reproduce it on their screen, fix it, and keep the design (colours, layout) unchanged unless they ask.
- Keep reports short: what changed, where, what's pending; say which branch you worked on, that main is untouched, and that nothing was published.
- "Make it like site X" means take the idea and fit it to this site's grid and box, **not** copy X's design.
- Never report a fix as done if you couldn't test it (e.g. scroll/wheel behaviour can't be tested with Framer screenshots). Say what you couldn't test.

---

## 13. Generation kit additions

- `generators/star-burn/`: **obsolete** (the star was replaced by the nebula shader, 11.4). `bake.js` + `package.json` (`npm i` → `@resvg/resvg-js`, then `node bake.js`), and the three live `flames-a/b/c.png`.
- `generators/page-art/`: Python generators that print one SVG each: `orbit_gen.py` / `orbit_wide_gen.py` (libraries orbiting a centre, 960×1020 / 1600×1020), `hdr_gen.py` / `hdr_w_gen.py` (page header with library pills on rings, 1200×520 / 1600×520), `blog_gen.py` (blog header, 1600×520).
- `samples/page-art/`: their SVG outputs plus flat menu-card art (`plans.svg`, `proj_flat.svg`, `reportflat.svg`, `stack.svg`, `stack_v2.svg`). These are reference art in the blue style; check the live page before assuming one is in use.
- Rules: **no 3D/perspective images**, no human photos, no nested box-in-box borders, transparent canvases, upload SVGs with `assetReference` in the same exec program (7.6).

---

## 14. Open items (as of 2026-11-30)

0. **Branches:** all feature branches (nebula, loader, nav hover, light theme: coral-foil, azure-river, muted-tide, sunbeam: vivid-dune, black-box fix: plush-fjord, Safari/Firefox nebula fix: nebula-rebuild, ring contrast: nebula-contrast) are **merged into main** and no longer exist. Other branches (backup, stable, backup-2 … backup-6, a second "backup-6" `b1tsvsmou`, blue) are old or the user's own; don't touch them.

1. **Nav dropdown scroll:** while the mouse is over an open nav dropdown (Services or Company), the mouse wheel must not scroll the page. Not done. Work on a new branch from main, on the existing dropdown frames `Z83lw87PG` / `OaMuB_eEu` (don't componentise them, see 12.2), and **test in a real browser on the Preview URL with a real wheel** (built-in browser or Claude in Chrome) before reporting it fixed.
2. **Dark-background banding / strip under the footer** (12.1): the "Dark background render fix" snippet is on main; the user hasn't confirmed it fixed.
3. **New CMS items need a light copy:** a new project or blog post must get a "(light mode)" image too (17.5), or light mode shows the dark cover. Ask the user before adding CMS content.
4. **Social share image:** blue version in the kit, not uploaded.
5. **Turnstile:** the user needs to give a Cloudflare Turnstile site key for both forms.
6. **Verify form email** in Framer (it showed as unverified).
7. **Blog auto-publish:** approve an hourly automation (needs explicit consent) or pick a plugin. Until then the user republishes after a post's date.
8. **Software Engineering card** on /features says "Go, C#, and TypeScript"; asked whether to change it to the full language list. No answer yet.
9. The user should confirm the security promises on /features are accurate.
10. **Leftover variable:** nav-card component `eQXsKWSFk` has an unused variable "Image (light mode)" `LL5UcWFWj`. The API can't remove it; the user can delete it in the Framer UI. It does nothing.
11. **Unused shader files:** `SunLite.ts` (`shader/D_A0CG2`, the earlier orange sun) and, since 2026-11-30, `NebulaLite.ts` (`shader/iu4sWuP`, replaced on the hero by `NebulaCanvas.tsx`) are no longer on any page. Delete them only if the user agrees. Keep a copy of `NebulaLite.ts` (it's in the nebula zip), because the component is built from it.
12. **Optional logo strip (branch trusted-by-stripe, section 18):** not merged, and **out of date**: it still has the old nebula ShaderNode and a shader change that breaks Safari. It needs the real client names and logos from the user, and a rebuild from main (section 18.2 warning). Never invent clients. Merge only when the user asks.
13. **Day Sky (light mode)** still uses a Framer ShaderNode that paints its full rectangle fading to white. The user hasn't reported a box in light mode. If Safari or Firefox ever show one, apply the section 19 approach: a code component with transparent output.

---

## 15. Hero nebula: how it was built and how to change it

Everything is in **`vedison-nebula-animation.zip`** (folder `nebula/`). Read `nebula/README.md` for the file list and commands.

> **Since 2026-11-30 the maths below runs inside the code component `NebulaCanvas.tsx`, not the Framer ShaderNode.** The model, data and controls are unchanged; only the host and the final output lines changed. Read section 19 before changing anything here; 15.4 "Changing it" is superseded by 19.4.

### 15.1 Model (all maths, no textures)
The shader recreates the user's reference image (`nebula/reference/original_reference.png`) from fitted numbers:
1. **Glow:** a sum of **24 anisotropic Gaussians** (centre, rotation, two widths, RGB) on a background `BG = (0.0204, 0.0286, 0.0746)`. They were fitted to a blurred, de-starred copy of the reference (`fitgauss.py`, sigma 12, K 24).
2. **Funnel rings:** the disk is a family of tilted ellipses whose centres slide along a direction as the radius grows (a funnel). For each pixel the ring radius `R` is found by 20 fixed-point iterations of `R = 0.5·R + 0.5·|q(R)|`. Fitted geometry (`geom.json`, image space `x ∈ [0, 2.1342]`, `y ∈ [0, 1]` top-down):
   - core `C = (1.26009, 0.12464)`, slide `S = (-0.18640, 0.49612)`, angle `0.43485` rad, tilt `0.38861`.
3. **Ring texture:** brightness along each ring is a log-multiplier made of Gaussian radial bumps (spacing `DR = 0.012`, 118 rings) times a Fourier series in θ with **M = 3** harmonics (7 coefficients per ring, 826 floats). Fitted by ridge least squares (`fit_rt.py 3 0.012 gauss_s12_k24.json`), plus a small RGB tint.
4. **Rotation:** each ring's θ is shifted by `ringSpin(r)·spin·time`, with alternating signs, so neighbouring bands turn opposite ways: r < 0.18 → +0.35, < 0.40 → −0.29, < 0.65 → +0.23, < 0.95 → −0.17, else +0.11 rad/s.
5. **Fold mask (smooth rim):** where the funnel folds over itself the ring solve becomes unstable and shows a jagged edge. It is masked out smoothly using four signals: the slope `dR'/dR`, the convergence at iteration 6 (`log(conv6)`), the final convergence error, and the distance perpendicular to the major axis. See the `fold` line in the shader. Don't go back to the old `fwidth` seam mask; it was blocky.
6. **Vapor:** a column above the core (width grows with height), animated with 3-octave fbm and domain warp, a slight darkening plus a soft cyan highlight.
7. **Framing:** aspect-correct mapping into image space, then `zoom` and `offsetX/offsetY`, then a square edge fade (`edge`) into `background`.

### 15.2 Controls
| Key | Default | Meaning |
|---|---|---|
| speed | 1 | global time scale |
| spin | 1 | ring rotation speed |
| detail | 1 | strength of the ring texture |
| streaks | **0** | procedural noise streaks. **Keep at 0**: in Framer's renderer it caused a dark crescent and specks |
| vapor | 1 | vapor column strength |
| brightness | 1 | output gain |
| offsetX / offsetY | 0.22 / 0.05 | shift of the whole picture; positive moves the core right / up |
| zoom | 1 | scale about the centre |
| edge | 0.72 | where the edge fade starts (0–1 of half size) |
| background | `#0C0C0C` | fade colour (must stay the page colour) |

Old ShaderNode: `resolutionScale: "performance"`. The code component renders at CSS size × min(devicePixelRatio, 1.5).

### 15.3 Lessons (don't repeat)
- **The first "heavy" version hung the user's browser** (they had to delete the branch). It had 128 Gaussians and an 8,695-float const array (M = 18, DR = 0.006). The lite version is ~11× cheaper per pixel. Keep const arrays to about 1k floats and Gaussians to about 24.
- Procedural "silk" or "streak" noise looked fine locally but produced artifacts in Framer. Keep `streaks` at 0.
- Avoid `pow()` on values that can be negative.
- An existing ShaderNode keeps its old control values when the file defaults change. Patch every `$control__*` on `RcZDbiUrv` (and check the replicas) after changing defaults.
- `api.files.evaluateFiles({ filePaths: [...], timestamps, width, height })` renders a shader file, but caches by path. To see a new version, write a temporary copy under a new name, evaluate it, then delete it.
- The canvas screenshot of the hero does show the shader, after a 2–3 second wait.
- The user wanted **identical shape and detail** to the reference, **rotating disks in different directions**, and **no images**. Never present a loose look-alike, and never use the reference PNG as a texture.

### 15.4 Changing it (old ShaderNode workflow, superseded by 19.4)
- Small tweaks (position, speed, brightness): change the control on the nebula instance (now `h1zKJ1bY4`) on a new branch from main.
- Changing the model: edit `nebula/shader/lite_template.glsl` / `lite_controls.ts`, regenerate with `python3 nebula/shader/genlite.py nebula/data/gauss_s12_k24.json nebula/data/rt_M3_dr0.012.json NebulaLite.ts`, preview locally with `nebula/tools/harness.py`, then `api.files.write("NebulaLite.ts", src)` on the branch and check desktop, tablet and phone. The repo copy of `NebulaLite.ts` is byte-identical to main (checked with a hash on 2026-11-28).

---

## 16. Loader code (exact copy of main)

`qiRgJX4nS` "Preload dark background", headStart, loadMode once, all pages:

```html
<style id="vedison-preload-bg">
html, body { background-color: #0C0C0C; color-scheme: dark; }
#vd-loader { position: fixed; inset: 0; z-index: 2147483647; background: #0C0C0C; display: flex; align-items: center; justify-content: center; transition: opacity 0.45s ease, visibility 0.45s ease; }
#vd-loader.vd-done { opacity: 0; visibility: hidden; pointer-events: none; }
#vd-loader .vd-ring { width: 36px; height: 36px; border-radius: 50%; border: 2px solid rgba(0, 119, 230, 0.18); border-top-color: #0077E6; animation: vd-spin 0.8s linear infinite; }
@keyframes vd-spin { to { transform: rotate(360deg); } }
@media (prefers-reduced-motion: reduce) { #vd-loader .vd-ring { animation-duration: 2s; } }
</style>
```

`NhMvqT7hM` "Page loader", bodyStart, loadMode once, all pages:

```html
<div id="vd-loader" aria-hidden="true"><div class="vd-ring"></div></div>
<script>
(function () {
  var el = document.getElementById("vd-loader");
  if (!el) return;
  var done = false;
  function hide() {
    if (done) return;
    done = true;
    el.classList.add("vd-done");
    setTimeout(function () { if (el.parentNode) el.parentNode.removeChild(el); }, 600);
  }
  if (document.readyState === "complete") hide();
  else window.addEventListener("load", hide);
  setTimeout(hide, 6000);
})();
</script>
```

---

## 17. Light theme (live on main)

All files for this section are in the image kit under **`generators/light-theme/`** (exact copies of main, hash-checked).

### 17.1 How it works
- **Dark is the default for every visitor, whatever their system setting.** Light mode is only switched on by the toggle in the nav. The user asked for this explicitly; don't add "follow system" behaviour.
- Custom code **`F9TTM8TSC` "Theme toggle (manual light/dark)"** (headStart, all pages, loadMode once):
  1. A script sets `html[data-vd-theme]` to `"light"` only if `localStorage["vd-theme"] === "light"`, otherwise `"dark"`.
  2. `<style id="vedison-theme-toggle">` redefines **every** colour token (`--token-<id>: … !important`) for `html[data-vd-theme="light"]` and `html[data-vd-theme="dark"]` (and `body`), sets `color-scheme` and the page background (`#FFFFFF` / `#0C0C0C`), and makes the loader background white in light mode.
  3. Autofill colours for both themes, and the hero switch: `#vd-sun` (Day Sky) is hidden in dark, `#vd-nebula` is hidden in light.
- **Whenever you change or add a token, regenerate this code**: edit `tokens.csv` (light and dark values), run `python3 custom-code/build_theme_code.py tokens.csv > out.html`, and write `out.html` into `F9TTM8TSC.code`. The generator reproduces the live code byte for byte (15,575 chars, SHA-256 `75b8d967b7397e01…`). Without this, the token's Framer light/dark values are overridden by the old CSS.
- **Toggle:** code component `ThemeToggle.tsx`, instance **`PtW71sPqB`** in the nav `WGPOiMqqt`, placed before `KIVN3foan`. Sun/moon icon button; it sets the attribute and `localStorage`. Controls: background, border, iconColor, radius, iconSize (bound to theme tokens).
- `DngEOuEXx` "Form autofill colors" also has a `prefers-color-scheme: light` rule; the theme CSS overrides it either way.

### 17.2 Tokens
`tokens.csv` lists every token with its light and dark value. Tokens added for the light theme:

| Token | Id | Light | Dark |
|---|---|---|---|
| Icon – #FFFFFF (theme) | `ZzqlXqdqX` | `rgb(20,20,22)` | `#FFFFFF` (icons that must flip, e.g. arrows) |
| Button – Text | `r9yabvHES` | `rgb(241,241,241)` | `rgb(241,241,241)` (Apply/Approve text stays white) |
| Glow – A / A mid | `me3ytYM2Q` / `c3S2Lpsgl` | `rgba(0,110,214,0.10)` / `0.035` | `rgba(0,153,255,0.18)` / `0.06` |
| Glow – B / B mid | `mB5rpODn4` / `e8fEMXROP` | `rgba(88,112,240,0.09)` / `0.03` | `rgba(0,153,255,0.16)` / `0.05` |
| Glow – end | `qwvyu2MXp` | `rgba(0,110,214,0)` | `rgba(0,153,255,0)` |
| CTA glow / CTA glow – end | `YugzMugmk` / `OYO6RhFs4` | `rgba(0,153,255,0.14)` / `0` | same |

Light values the user tuned (don't change without asking):
- Hero background `lH_34v73x` white; hero tiles `CTviO2IgX` `rgb(248,248,249)` (made paler on request).
- Tile hover `xUxdfXZDX` `rgba(0,153,255,0.28)` and card hover `m2LYvUFG2` `rgba(0,153,255,0.05)`: blue in both themes. (They were briefly sun-coloured and grey; the user then asked to restore the bluish theme.)
- Assess tag uses the same blue as Build; the Run tag turns green only in the Run step.
- AnimatedGlow (`Ygfr7CAtG`) and the CTA glows take their colours from the Glow tokens, so they follow the theme. The light glow is a soft blue with a slight violet second light, "barely there".

### 17.3 Checking light mode
- The Framer canvas now always shows **dark** (the default script runs there too), so `tree.screenshot(…, { theme: "light" })` doesn't show light mode. Options: a branch preview with `localStorage.setItem("vd-theme","light")` set in a real browser; a temporary node on a branch; or for shaders, `api.files.evaluateFiles`.
- Check desktop, tablet and phone in both themes before reporting.

### 17.4 Light hero: Day Sky (clouds + a faint sunbeam, no sun)
- ShaderNode **`E5UjP3q0P`** "day-sky", shader **`shader/bO7_Npa:default`**, file **`DaySky.ts`** (title "Day Sky"; 5,176 chars, SHA-256 `d2c7b18c913eaeb5…`), inside `crRuIL_vc` (elementId **`vd-sun`**), shown only in light mode. Pure GLSL, no images (same rule as the nebula).
- Look: a clear **blue daytime sky** (almost white at the top, deeper blue lower down), drifting white vapour clouds, and **a faint warm-white beam of sunlight** slanting down from **outside the frame at the top right** towards the lower left, with soft light shafts that drift and shimmer slowly. **There is no visible sun.** The user asked to remove the sun disc/corona and keep clouds only plus a faint beam; the user approved this result ("perfect").
- The beam is drawn as a veil *in front of* the clouds (otherwise it disappears behind them). It is subtle on purpose: clearly visible on blue sky, nearly invisible over white cloud.
- Instance values on main (primary and both replicas): speed 1, flames 1 (**Light Shafts**), size 0.17 (**Beam Width**, cone half-width = size × 1.25 rad), brightness 1 (**Beam Strength**, max 1.5), offsetX 0.45 / offsetY 0.62 (**Source X/Y**: the hidden light source, just above the top-right corner), clouds 0.9, **cloudSpeed 3.5**, **vivid 0.6**, edge 0.72, background `#FFFFFF`. File defaults equal these except cloudSpeed and vivid (1).
- Control ids kept their old names (`flames`, `size`, `brightness`, `offsetX/Y`) so the instance values carried over; only the titles changed.
- History, so you don't repeat it: orange "burning sun" → "spacy" sun → **blue sky, not orangish** → sun removed, faint beam (current). Clouds: "too soft" → puffier clouds were "too harsh, visible lines, revert". The user wants **contrast without lines**: white clouds on a deeper blue, less blue at the top-left, more blue where the clouds are. Thin, line-like beam shafts were softened for the same reason; keep them soft.
- "Strong for 1 s, then fades" / colour flash on load: Framer shows a pre-rendered snapshot before WebGL starts. A fresh ShaderNode fixed an orange→blue flash earlier. If a flash comes back, make the first frame match (the `vivid` boost exists for that).
- To change it: edit `DaySky.ts` on a new branch; preview with a temp copy whose defaults match the instance (cloudSpeed 3.5, vivid 0.6) and `evaluateFiles` (timestamps 0–10 s); a second copy with Clouds 0 shows the beam alone. Then patch `$control__*` on `E5UjP3q0P`. Delete temp files afterwards.

### 17.5 Light images (CMS, nav cards, Plans hero)
Dark images are untouched; light copies are shown on top **only in light mode** by the code component **`LightModeImage.tsx`**:
- Props: `image` (ResponsiveImage, the light image), `map` (text, one `darkKey=lightUrl` per line, used when the light image depends on which dark image is showing), `fit`.
- It renders `div.vd-lmi` with an `<img class="vd-light-only">`. While the light image shows, CSS `:has(> .vd-lmi) > [data-framer-background-image-wrapper]{opacity:0}` hides the dark fill underneath, so no dark edge peeks out.
- CMS fields added (non-destructive, user-approved) to the live collections: Blog (Blue) `sG_dfNosb` **"Image (light mode)" `oBEi0m7IP`** and **"Author Avatar (light mode)" `ZvoHcQKlA`**; Projects (Blue) `C4DdF9a_d` **"Cover (light mode)" `e65x2Tsu2`**. Every current item has them filled.
- Instances: covers `d4S2yV9Yd`, `RUHKLnZ_W`, `dV832qQUj`, `y2EubxUAq`, `KU3AiHpEA`; avatars `Ay6FTsqM_`, `a51EN_kxT`, `nqV5JSRCE`, `VY0iKNAg2`, `zfizaRLuu`; nav card `f3_JOc2ja` (uses `map`); Plans hero `COHKgtWNO`.
- Asset pairs: `assets.csv` (URL = `https://framerusercontent.com/images/<hash>.svg`).
- **Making a light copy of a new image:** fetch the dark SVG inside a Framer exec (`fetch` works there; the agent workspace gets 403 from framerusercontent.com), apply the colour map in `recolor.py` (`--kind cover|nav|plans`), upload with `tree.assetReference("data:image/svg+xml;base64,…")` in the same program, and put it in the item's "(light mode)" field.
  - Main mappings: `#0C0C0C→#F4F4F6`, `#111→#FFFFFF`, `#262626→#E4E4E7`, `#7A7A7A→#58585A`, `#F1F1F1→#141416`, `#09F→#006ED6` and `#AED6FE→#006ED6` (covers; nav/Plans use `#0088EE` / `#0B5CAD`), `#56F487→#16A34A`. Plans hero also lowers the glow `flood-opacity` from .8 to .14.
  - The user rejected swapping the grey outer / white inner backgrounds on covers; only text colours were adjusted.
- **V avatar (light):** a hand-written 512 px SVG, `#F0F0F2` square, `#0A84F0` V strokes, mitred joins, no glow. Recolouring the dark avatar looked blurry and rough with a broken circle edge; don't go back to that.

### 17.6 Gotchas
- `elementId` isn't rendered inside CMS collection lists, so ID-based CSS doesn't work there. Use class-based CSS from a code component (as LightModeImage does).
- The icon token `keTxnJW75` is transparent in light mode. Stroke-only arrows that used it as fill disappeared; set their fill to null and use `ZzqlXqdqX`.
- A batch SVG edit once inserted `style=` in the wrong place (labels ended up inside a rect). After regex edits on SVGNodes, screenshot them.
- A nav-card component variable couldn't be exposed as a prop (`exposeInProps`), which is why the nav card uses the `map` prop instead.

---

## 18. Optional feature (NOT on main): client-logo strip in the home hero

**Status (2026-11-30):** built on branch **`trusted-by-stripe`** (id `c99dv8o9g`; it was created as `pearl-pebble` and the user renamed it). The branch preview URL comes from `api.publishing.status().urls.branch` while you're on the branch; it changes when the branch is renamed, so don't hard-code it. **Not merged.** Main and the live site do not have it. The user asked for it as an "experimental feature" modelled on the "Trusted by" logo row on synadia.com, visible on page load, directly under the hero text.

### 18.1 What the user finally accepted
- **The hero must keep exactly main's size**: desktop 870 px, tablet 460 px, phone 498 px (at the editor's 1200 / 810 / 390 widths). "YOU SHOULD NOT INCREASE ITS VERTICAL SIZE AT ALL. You should optimize the content to find room."
- **The animation box (nebula / day sky) must look exactly as on main**: same size, same place relative to the tiles, same soft edges.
- **Desktop recipe (the user dictated it):** "cut one row from the top of the checked background, cut one row from the bottom, then fit the stripe".
- **No "Trusted by" label** (the user had it removed). Just the sliding logos.
- **Placeholders only.** 8 dashed slots "Client logo 01…08". The user has not named any clients; don't invent any.

### 18.2 How it is built (all on trusted-by-stripe)

**Desktop (hero `WbTF53cgn`, padding 65 px all sides, height auto, unchanged):**
- Tile grid `xHx98UZiQ` has 13 row frames named `tiles`, each 56 px tall with a 1 px gap. In top-to-bottom order:
  - `ys235o4yO`, `J20xTkc3Z`: full rows.
  - `A6hlIhGCv`: 4 tiles each side.
  - `EoxaIm2ak`, `UVH8mDSEO`, `vU14MiMbm`, `ZaPsAUv_7`, `vwclp_II1`, `D_55tVMlf`, `Ce5LseWU0`: 3 tiles each side.
  - `PzW7EWUnB`: 4 tiles each side.
  - `tgm97L4Eo`, `eFp4NQt4M`: full rows.
  
  The centre tiles of rows 3–11 have opacity 0. **That empty middle is where the animation box sits; the box covers rows 3–11 exactly.**
- Row 1 `ys235o4yO` and row 13 `eFp4NQt4M` → `visible: false`. That frees 2 × 57 = 114 px.
- The strip **`KvBtIH0IF` "client logos (experimental)"** is the last child of the hero, **in normal flow** (relative), width 100 %, **height 113 px** (113 + the hero's 1 px gap = 114 px). It is a horizontal stack, centred vertically, with no fill and overflow clip. The hero stays at 65 + 626 + 1 + 113 + 65 = 870 px.
- Because the top row is gone, the tiles move up 57 px. The box and the text must move up with them, otherwise the box covers the wrong rows:
  - star-clip `d0Beaqvsf` and sun-clip `crRuIL_vc`: `centerAnchorY` removed, **`top: 122.5px`**. On main they are centred, so their top is at 179.5 px = the start of row 3.
  - hero_content `dZHUJ9xIn`: `centerAnchorY` removed, **`top: 178px`**. On main it is centred at 235 px.
  
  These are **plain top pins, no transforms** (see 18.4).

**Strip contents:**
- marquee `WRwZlKwFb`: 1fr × 40 px, overflow clip, with an alpha mask `linear-gradient(90deg, transparent 0%, black 10%, black 90%, transparent 100%)` so the logos fade in and out at the ends. A mask works in both themes; there are no colour overlays.
- ticker `TfADfW6lK`: Framer's native `tickerEffect: { velocity: 40, hoverModifier: "0%" }` (it pauses on hover), gap 56, overflow clip. Framer duplicates the children itself, so there's no need to repeat the slots.
- 8 slots (`jT40Ui0lg` …): 132 × 36 px, radius 6, 1 px dashed border `var(--token-C6xUGshQN)`, text preset Caption `BDcTq9iWn`.
- **To add real logos:** replace each slot with an image or SVG frame of the same height, in monochrome. Ideally provide light and dark versions, or one neutral-grey SVG that works on both.

**Tablet / phone (no tile grid on these breakpoints):**
- The strip replica is **absolute**, pinned inside the hero's existing bottom padding:
  - tablet `X6BV_pS0LKvBtIH0IF`: left/right 32, bottom 0, height 60 (= tablet bottom padding 60).
  - phone `j7elMKdVRKvBtIH0IF`: left/right 16, bottom 0, height 80 (= phone bottom padding 80).
  
  The hero sizes stay 460 / 498. On phone the strip sits just under "Book a Call".
- The clips and text keep main's tablet/phone positions (their replicas have their own `top: 0` / relative layout).

**Warning (2026-11-30): this branch is now out of date with main's hero.** Main replaced the ShaderNode `RcZDbiUrv` with the code component `NebulaCanvas.tsx` (section 19). trusted-by-stripe still has the old ShaderNode with the straight-alpha shader below, which **broke in Safari** (solid blue sheet with black holes). Before shipping the strip, redo it from main (or bring main's nebula into the branch) and drop this shader change.

**Nebula shader change (branch only, file `NebulaLite.ts`):** see 18.3. The branch file is `nebula/optional-logo-strip/NebulaLite_transparent-edges.ts` (12,776 chars, SHA-256 `481335f927cda852…`). Main's file is unchanged (`fe93efb631cf9fd5…`). **If trusted-by-stripe is merged, this shader change goes to main too.** That is intended, because it also prevents the black box on main.

### 18.3 The "black box" problem and its fix
- **Symptom (user's browser, a Mac):** the nebula box has soft edges at first, then "turns black after a while" into a hard dark rectangle that's darker than the tiles around it. In the Claude browser pane it never happened, and on vedison.io the user saw soft edges.
- **Most likely cause (not proven, couldn't be reproduced here):** the page first shows Framer's pre-rendered still image of the shader, then swaps in the live WebGL canvas. The shader painted its whole rectangle, fading to `u_background` (#0C0C0C). On the user's display, WebGL output is apparently drawn a shade darker than the CSS page colour, which is related to the "dark background bands" in 12.1. So the rectangle edge shows.
- What rules out the layout: on the deleted branch electric-dune the box was in exactly main's position and size, with no transforms (every rect matched main), and it still turned black in the user's browser.
- After the fix below, the user replied "Aha" and moved on, which suggests it worked. Nobody confirmed it in the user's browser over time, so if it comes back, look at the shader output first, not the layout.
- **Fix:** at the end of the fragment shader, output only what is brighter than the background, with alpha. Let `a` be the largest channel of `(c − bg) / (1 − bg)`. The colour is `(c − (1 − a)·bg) / a` with **straight (non-premultiplied) alpha**. Where the result matches the background it is transparent, so the page and tiles show through and there is no rectangle to mis-render. The composite over #0C0C0C is mathematically the same as before.
- **Caveat:** the Framer shader canvas uses **straight alpha**. Premultiplied output (`vec4(pm, a)`) made the nebula visibly dim. Divide by `a`.
- The light-mode `DaySky.ts` still paints its full rectangle, fading to white. It has not been changed, and the user hasn't reported a white box. If they do, apply the same technique with the background set to white.

### 18.4 Mistakes made while building this (don't repeat them)
1. **Ask whose logos.** The user chose placeholders. Never put real company names in without the user giving them.
2. **Don't change the hero's height** in any way:
   - Not by putting the strip in flow below the tiles (the hero grew).
   - Not with `height: 100vh` / `minHeight`.
   - Not with fixed 600 px ("crushed") or 700 px (the tile rows get cropped mid-row).
   - Not by adding padding to the strip.
   
   The user checks the hero height against main.
3. **Don't move the strip into the hero text block** (under the CTA, over the art). The user said "revert it, you should adjust the hero section size".
4. **Don't overlay the strip on top of tile rows.** That leaves half-rows peeking out, overlaps, and a border line covering the hero border.
5. **Don't remove middle tile rows** (rows 3–11). That shrinks the empty middle that frames the box, so the box covers tiles ("You broke the original look of the center animated box"). Only rows 1 and 13 (or 2 and 12) can be removed, one from each end.
6. **Removing a top row moves everything under the centred box.** Re-pin the box and the text by exactly one row (57 px).
7. **Don't use `translateY` (or other transforms) to move the hero clips or text; use `top` pins.** I first blamed a transform for the black box (a separate compositing layer). That was wrong, or at least not the whole story: the box also turned black without any transform (see 18.3). Top pins are still the safer, simpler choice.
8. Removing the strip's border, the "Trusted by" label and the strip's background fill were all user requests. **No border, no label, no fill.**
9. Keep the tile pattern symmetric: the same number of full rows above and below the box.
10. The user dislikes iterative guessing. **Before reporting, measure.** Use `getRect` on the hero, grid, clips and content on both the branch and main and diff them. `getRect` can return stale values right after a patch, so cross-check with a screenshot.
11. When the user says "DO NOT TOUCH ANYTHING" plus explicit steps, do exactly those steps, then state the side effect and offer the fix. Don't apply it unasked.
12. **Verify on the published branch preview, not only the editor.** Use the URL from `api.publishing.status().urls.branch` once the user has published. Open it in the built-in browser with `resize_window` 1440×900 and `colorScheme` dark/light, then measure the DOM (`[data-framer-name="tiles"]`, `#vd-nebula`, `#vd-sun`). Wait at least 10 s, because the live shader replaces the still image. Reset the viewport afterwards.
13. In the editor canvas, `vh` heights and `getRect` can differ from the live page, and the canvas is dark-only with no motion.

### 18.5 Related false alarm: "the dark/light toggle is disabled, always light"
Nothing in the project had changed: the theme code `F9TTM8TSC` and the toggle `PtW71sPqB` were byte-identical on main and the branch.

- On vedison.io in the built-in browser, the page loaded dark with a light OS setting, and clicking the toggle switched light ↔ dark and stored the choice.
- On a published branch preview, the theme code was present: setting `localStorage["vd-theme"]="light"` gave light mode. I didn't click the toggle there.

Most likely explanation (unconfirmed): the user was in **Framer's built-in Preview (the ▶ button)**, which apparently doesn't run the site's custom code. The page then follows the OS setting and the toggle has nothing to switch. Ask where the user is looking, and check theme work on a published preview.

### 18.6 To ship it
1. Get the real client list and logo files from the user (monochrome SVG, ideally a light and a dark variant).
2. Replace the 8 placeholder slots on trusted-by-stripe. Keep the strip height at 113 px on desktop.
3. Check the published preview at 1440×900 in both themes, waiting more than 10 s. Also check tablet and phone.
4. Merge only when the user asks. **Do not merge the branch as it is:** its NebulaLite transparent-edge change and ShaderNode are obsolete (see the warning in 18.2 and section 19). Rebuild the strip on a fresh branch from main.

---

## 19. Nebula in Safari and Firefox: the problem, the fix (on main since 2026-11-30), and mistakes to avoid

### 19.1 Symptom
On the user's Mac, **Safari and Firefox** showed the hero nebula differently from Chrome/Opera:
- the glow ran into the top-right edge of the box with a **hard line**;
- the box was a **darker rectangle** than the tiles and page around it;
- the vapour/glow looked like a **flat "solid blue"**.

Measured on the user's own screenshot: inside the box 15/255, the tiles and page next to it 30–36. In Chrome the box and page were both 30, so it blended in.

### 19.2 Cause
The old Framer ShaderNode (`NebulaLite.ts`) painted the **whole 856×513 rectangle**, fading to a solid `#0C0C0C`. It then relied on the clip's **`mix-blend-mode: lighten`** to hide that rectangle against the page. Safari and Firefox don't composite that WebGL box plus blend the way Chrome does, so the box's own near-black showed as a darker rectangle with hard edges. Against that darker frame, the glow read as flat blue.

### 19.3 Fix (merged to main from branch nebula-rebuild)
- New code component **`NebulaCanvas.tsx`** (component `codeFile/sU6wYlJ:default`). The current file on main has SHA-256 `092dd165e3c1aa83…` (after 19.7); the first version was `961c47d83adba179…`. It creates its **own WebGL2 canvas** and runs the **same NebulaLite fragment shader**, so the maths, controls and look are unchanged.
- Only the last lines of the fragment shader differ. The output is **transparent and premultiplied**, with the context set to `premultipliedAlpha: true`. Only light brighter than the page colour is drawn. The page shows through everywhere else, so there is **no box and nothing to mismatch**. The exact formula is in 19.7 (the first version's formula was replaced there).
- Instance `h1zKJ1bY4` replaced ShaderNode `RcZDbiUrv` inside the clip `d0Beaqvsf`. The clip and its replicas were set to **`blendingMode: normal`**.
- Checked before merge:
  - Old and new drawn at the same moment on the live page in a Chrome engine differed by **2/255 on average** (p99 13).
  - The editor screenshot showed no box edge (page 12, box edge 11–12).
  - The user then checked Safari and Firefox and said **"Fixed"**.
- Source and rebuild tools: `vedison-nebula-animation.zip` → `nebula/canvas/` (`NebulaCanvas.tsx`, `canvas_tpl.txt`, `gen_canvas.py`, README).

### 19.4 Changing the nebula now
- **Small tweaks:** change the `$control__*` values on `h1zKJ1bY4` (replicas inherit them) on a new branch from main.
- **Maths changes:**
  1. Edit `nebula/shader/NebulaLite.ts` (or its generator).
  2. Rebuild with `python3 nebula/canvas/gen_canvas.py NebulaCanvas.tsx`.
  3. Run `api.files.write("NebulaCanvas.tsx", src)` on the branch.
- **Checking:** `evaluateFiles` can't render code components. Use `nebula/tools/harness.py` on the `.ts`, `tree.screenshot("WbTF53cgn")`, and the built-in browser on the published branch preview.
- **Keep these:** the exact transparent output (19.7), `premultipliedAlpha: true`, the pixel density `max(devicePixelRatio × 0.75, 1)`, the bottom-up `v_uv` (`a_pos.y*0.5+0.5`; the top-down mapping draws it upside down), and blend `normal`.

### 19.5 What did NOT work (don't repeat)
Each of these got "no change" or made it worse:
1. `precision highp` in the shader, and rewriting the vapour noise so its inputs stay small. That wasn't the cause.
2. `resolutionScale: 1` on the ShaderNode.
3. Computing UVs from `gl_FragCoord / u_resolution`, on the theory that the quad was stretched. It wasn't.
4. CSS edge masks on the clip.
5. **Straight-alpha output on the Framer ShaderNode** (its canvas is `premultipliedAlpha: false`). Safari then showed a **solid blue sheet with black holes**: it ignored the alpha. Framer's own shader canvas can't be made reliably transparent; host the shader yourself, as the code component does.
6. A Firefox/Safari-only code override with an SVG colour-curve filter on the clip.
7. A Firefox-only site-wide CSS snippet lifting all dark-theme grey tokens. The user hated the **grey layer** ("remove that gray layer you added").
8. Explaining the issue as "Firefox colour management" and offering options instead of fixing it. The user wants a fix, not a diagnosis.

### 19.6 Lessons for working with this user on visual bugs
- **Look at what they see.** Computer use can view their browsers read-only:
  1. `computer_resolve_access` → `computer_request_access` for Firefox, Safari, Chrome and Opera at tier "read".
  2. `computer_app_screenshot` / `computer_app_zoom`.
  3. Measure pixels with PIL on the saved screenshot.
  
  Their uploaded screenshots are in `/mnt/user-data/uploads/` (newest by time). Compare the same region in a working and a broken browser before changing code.
- Firefox and WebKit can't be installed in the workspace (Playwright CDN blocked; installing Firefox from conda-forge was refused by the safety check). Verification in those browsers needs the user's machine and a **published** branch preview. You must never publish; ask them to publish, then look at their windows yourself.
- Don't ask questions once the user says "Don't ask questions". Make a new branch from main for each attempt. The user deletes branches that fail, so recheck `listBranches()` at the start of each turn.
- After `switchBranch`, re-read and hash files before editing (stale reads happen).

### 19.7 Ring contrast follow-up (branch nebula-contrast, merged 2026-11-30)
- **User feedback** on the first rebuild: "The old version (in backup-6) has a bit wider rings and would stand out a bit more."
- **What backup-6 showed:** both branches named backup-6 (`qgromg5es`, `b1tsvsmou`) show main's content in the editor, and neither has a published preview (404). So the comparison was made against the old shader maths, not the branch.
- **Cause:** the first transparent formula (`col = max(c − page, 0)·edge`, `alpha = max(col)`) composites to `c − page·alpha`. That is slightly darker than the old `lighten` result `max(c, page)`: on average 2.3/255, up to 11/255, in the bright parts. So the rings had a little less contrast.
- **Fix (exact):** with page colour `pg`:
  - `ce = mix(pg, clamp(c·brightness), edgeFade)`
  - `oa = max channel of max(ce − pg, 0) / (1 − pg)`
  - `pm = max(ce, pg) − pg·(1 − oa)`
  - `fragColor = vec4(clamp(pm, 0, oa), oa)` (premultiplied)
  
  Over the page this equals `max(ce, pg)`, i.e. the old look. Measured in a Chrome engine at t = 5, 20 and 40 s: mean difference 0.3/255, max 1/255. The first formula was 2.3 and 11.4.
- **Pixel density:** Framer's runtime uses `max(devicePixelRatio × resolutionScale, 1)`, and `"performance"` = 0.75. The component now uses `max(devicePixelRatio × 0.75, 1)` instead of `min(devicePixelRatio, 1.5)`. That's the same on a Mac (DPR 2 → 1.5). On DPR 3 phones it's now 2.25, as before.
- **Variable names:** inside the fragment shader, don't name new variables `C`, `S`, `R`, `P`, `q` or `t`; the nebula maths already uses them. `C` caused a "redefinition" compile error during testing.
- **How to measure old vs new without the user:**
  1. Fetch the page's code module that contains `ringSpin`.
  2. Take the fragment up to `vec2 ev = …`.
  3. Render each output variant in an offscreen WebGL2 canvas (`preserveDrawingBuffer`, `readPixels`).
  4. Composite in JS: old = `max(v, 12)`, new = `v + 12·(1 − a)`.
  5. Diff the two.
