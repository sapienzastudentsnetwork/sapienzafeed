# sapienzafeed

> 🇮🇹 **Cerchi la versione italiana?** Leggi [README.md](README.md).

[![Website](https://img.shields.io/badge/%F0%9F%8C%90%20Website-sapienzastudents.net%2Fsapienzafeed-822433?style=flat-square)](https://sapienzastudents.net/sapienzafeed/)
[![Telegram Channel](https://img.shields.io/badge/Telegram-@SapienzaFeed-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://telegram.me/SapienzaFeed)

A **fast, accessible, customizable static mirror** of the degree course pages and lecturer noticeboards from the Sapienza University of Rome Course Catalogue (`corsidilaurea.uniroma1.it`), paired with an automated real-time Telegram notification feed.

> [!WARNING]
> **Unofficial Project & Disclaimer**
>
> **sapienzafeed** is an independent, **unofficial** student-run project created within [Sapienza Students Network](https://sapienzastudents.net/). It is **not affiliated with, endorsed by, or officially connected to Sapienza University of Rome**, its Faculties, or its Departments.
>
> All institutional content belongs to its respective authors and to Sapienza University of Rome and is automatically mirrored from publicly accessible pages. Information is provided *"as is"*, with no guarantee of completeness, accuracy, or instantaneous synchronization: for legally binding deadlines, calls, exam dates, regulations, and official notices, **always verify the official university portals** (directly reachable via the **`🌐 Source`** / **`🌐 Fonte`** button on every page). The authors accept no liability for any discrepancies, delays, missed notifications, or damages arising from the use of this website or Telegram channel.

---

## Current Scope

At the moment, **sapienzafeed** focuses primarily on the **degree courses** and **lecturers** belonging to the **Department of Computer Science (Dipartimento di Informatica, DI)** at Sapienza University of Rome:

| Degree Course | Code | Level | Languages | Page on sapienzafeed |
| :--- | :---: | :--- | :---: | :--- |
| **Informatica** | `33503` | Bachelor's Degree | IT | [Open ↗](https://sapienzastudents.net/sapienzafeed/corsidilaurea/33503/it/index.html) |
| **Informatica - erogato in modalità prevalentemente a distanza** | `33504` | Bachelor's Degree | IT | [Open ↗](https://sapienzastudents.net/sapienzafeed/corsidilaurea/33504/it/index.html) |
| **ACSAI** *(Applied Computer Science and Artificial Intelligence)* | `33502` | Bachelor's Degree | IT / EN | [Open ↗](https://sapienzastudents.net/sapienzafeed/corsidilaurea/33502/en/index.html) |
| **Computer Science** | `33508` | Master's Degree | IT / EN | [Open ↗](https://sapienzastudents.net/sapienzafeed/corsidilaurea/33508/en/index.html) |
| **Cybersecurity** | `33516` | Master's Degree | IT / EN | [Open ↗](https://sapienzastudents.net/sapienzafeed/corsidilaurea/33516/en/index.html) |
| **Data Science** | `33519` | Master's Degree | IT / EN | [Open ↗](https://sapienzastudents.net/sapienzafeed/corsidilaurea/33519/en/index.html) |

Alongside these six degree courses, the site maintains a searchable directory of **roughly 160 lecturers** ([Lecturers EN](https://sapienzastudents.net/sapienzafeed/lecturers/en/index.html) · [Docenti IT](https://sapienzastudents.net/sapienzafeed/lecturers/it/index.html)), each with a bilingual profile page featuring contact details, noticeboard news, office hours, CV, and an optimized course catalogue table.

---

## Telegram Channel: `@SapienzaFeed`

So you don't have to manually check course portals and dozens of professor noticeboards every day, every detected update is automatically posted to the project's Telegram channel:

👉 **[https://telegram.me/SapienzaFeed](https://telegram.me/SapienzaFeed)**

The channel delivers real-time alerts for:
- **Degree course announcements**: every newly published or modified announcement is posted with a direct link to that exact announcement anchor. When the same announcement appears across multiple degree courses or languages, it is automatically grouped into a single message (dynamically edited as more courses publish it) to prevent channel spam.
- **Lecturer noticeboard updates**: every genuine text or link change (such as Google Classroom codes, Google Meet links, exam results, or lecture reschedulings) triggers a notification containing both the **link to the updated lecturer page** and a **direct GitHub commit diff link**, so you can immediately see what was added, edited, or removed.

---

## Comparison with Official Pages

### 1. Degree Course Homepage (Real Data: Applied Computer Science and Artificial Intelligence `33502`)

Course homepages are reorganized with an instant search bar, **featured announcements** in native collapsible blocks, categorized tabbed navigation (*Attendance*, *Guides and procedures*, *Services and opportunities*, *Course information*, *Course presentation*, *External links*), and a unified **Timetables** dropdown aggregating multiple sources in one place.

| Official Page (`corsidilaurea.uniroma1.it`) | `sapienzafeed` |
| :---: | :---: |
| ![Official Sapienza page - Applied Computer Science and Artificial Intelligence](docs/screenshots/official-course-acsai.png) | ![sapienzafeed - Applied Computer Science and Artificial Intelligence](docs/screenshots/sapienzafeed-course-acsai.png) |

### 2. «Attendance» & Added External Links (Real Data: Applied Computer Science and Artificial Intelligence `33502`)

On the official portal, the *Attendance* page bundles direct links, long expandable blocks (such as OFA, Apprenticeship, Tutoring, and Graduation), and the *How to* sidebar into a single page. **sapienzafeed** splits and distributes each item into the appropriate category tabs (*Attendance*, *Guides and procedures*, *Services and opportunities*): long text sections become standalone HTML pages under `attendance/` while direct links and the *How to* menu are reorganized into sorted lists, alongside a new **External links** tab with useful student shortcuts (Department, Faculty, course Wiki, and Telegram group).

| Official «Attendance» Page | `sapienzafeed`: «External links» Tab |
| :---: | :---: |
| ![Official Sapienza page - Attendance (ACSAI)](docs/screenshots/official-course-acsai-attendance.png) | ![sapienzafeed - External links for ACSAI](docs/screenshots/sapienzafeed-course-acsai-external-links.png) |

### 3. Lecturer Page (Simulated Comparison with Fictitious Data)

Each lecturer page displays profile info, clickable email (`mailto:`), **News** noticeboard, **Receiving hours**, **Curriculum**, and **Course catalogue** inside clean collapsible blocks. In particular, the **Course catalogue** table is streamlined by merging the original 8 columns (*Code*, *Teaching*, *Year*, *Semester*, *Language*, *Course*, *Course code*, *Curriculum*) into **5 compact, readable columns** sorted deterministically, with standardized external link indicators (`↗`).

| Official Page (`corsidilaurea.uniroma1.it`) | `sapienzafeed` |
| :---: | :---: |
| ![Simulated official lecturer page with fictitious data](docs/screenshots/official-lecturer-fictitious-en.png) | ![sapienzafeed lecturer page with fictitious data](docs/screenshots/sapienzafeed-lecturer-fictitious-en.png) |

> *Note: both screenshots above use fictitious data (`ROSSI MARIO`) while faithfully reproducing the actual layout of both sites and typical noticeboard entries (e.g. Google Classroom codes/links and Google Meet links).*

---

## Key Improvements & Features

### Accessibility

Readability and accessibility across desktop and mobile devices are core priorities:

- **Built-in OpenDyslexic Font**: toggleable with a single click (`OpenDyslexic`) from the top bar on any page. The `WOFF2` font files (`Regular`, `Bold`, `Italic`, `Bold-Italic`) are self-hosted with zero external requests, normalized via `font-size-adjust`, saved in `localStorage`, and synchronized live across all open tabs.
- **Auto-generated Table of Contents, `#` Anchors & Deep-Linking**: long pages include an automatic **Table of Contents** and clickable `#` heading anchors that copy the direct URL to the clipboard; opening a `#hash` link automatically expands any parent `<details>` sections.
- **Overflow-free Responsive Layout**: horizontally scrollable responsive tables (`.table-responsive`), safe breaking of long URLs and headings (`overflow-wrap: anywhere`), dynamic top-navbar stacking when space gets tight, and adaptive category navigation (pills on desktop, `<select>` dropdown on mobile).

| Standard Font (`sapienzafeed`) | `OpenDyslexic` Font Enabled (`sapienzafeed`) |
| :---: | :---: |
| ![ACSAI announcements with standard font](docs/screenshots/sapienzafeed-accessibility-standard-en.png) | ![ACSAI announcements with OpenDyslexic font enabled](docs/screenshots/sapienzafeed-accessibility-opendyslexic-en.png) |

### Print & «Save as PDF»

Every content page (announcements, objectives, organization, lecturer profiles, etc.) includes a dedicated **`🖨️ Save as PDF`** button in the top bar, designed to produce clean documents ready for archiving or sharing:

- **Automatic Section Expansion**: before opening the print dialog, `beforeprint` and `afterprint` hooks automatically expand all collapsed `<details>` blocks (including nested ones like *Contacts*, which on the official site remain hidden and print only the word *"Contacts"* without the email addresses) and restore their original state afterward.
- **Dedicated Print Stylesheet (`@media print`)**: strips navigation bars, control buttons, the Table of Contents, and the *Back to top* button, applies uniform A4 margins, and keeps individual blocks cleanly separated.

| Printed from Official Page (`corsidilaurea.uniroma1.it`) | «Save as PDF» from `sapienzafeed` |
| :---: | :---: |
| ![A4 print of official ACSAI Contact us page](docs/screenshots/official-print-acsai.png) | ![A4 print of ACSAI Contact us page on sapienzafeed](docs/screenshots/sapienzafeed-print-acsai.png) |

### Themes & Custom Palettes

The **`🌓 Theme`** slide-over panel (available on every page) gives full control over visual appearance with zero Flash of Unstyled Content (applied synchronously in `<head>`):

- **Built-in Presets**:
  - **Auto** (follows the OS `prefers-color-scheme` preference);
  - **Light**;
  - **Dark**, with **6 variants**: *Default* + 5 **Catppuccin Mocha** variants (*Rosewater*, *Mauve*, *Red*, *Green*, *Blue*).
- **Custom Theme**: pick or type HEX codes for 4 base colors (**Background**, **Secondary BG**, **Text**, and **Accent**) and let the theme engine automatically derive all remaining CSS tokens following **WCAG** (*Web Content Accessibility Guidelines*, the international standards for web color contrast and legibility, enforcing a minimum `4.5:1` contrast ratio on elements such as table headers).
- **JSON Export / Import & Cross-Tab Sync**: export your custom palette to `sapienzafeed_theme.json`, import it on another browser or device, or reset it with one click. Theme and font preferences sync instantaneously across open browser tabs.

| Dark Theme: Catppuccin Mocha (Mauve) on ACSAI | Custom Theme (Sapienza burgundy palette) on ACSAI |
| :---: | :---: |
| ![Catppuccin Mocha Mauve theme on ACSAI](docs/screenshots/sapienzafeed-theme-catppuccin.png) | ![Custom theme on ACSAI](docs/screenshots/sapienzafeed-theme-custom-en.png) |

### Useful External Links Added

Beyond official Sapienza content, **sapienzafeed** surfaces helpful links that are otherwise scattered across multiple websites:

- **«External links» tab** on every degree course:
  - **Department of Computer Science (DI)** website (`di.uniroma1.it`);
  - **Faculty I3S** website (`i3s.web.uniroma1.it`);
  - **Course Wiki** on `sapienzastudents.net`;
  - Dedicated student **Telegram Group** for that specific degree course.
- **«Timetables» menu** under *Attendance*: groups all available timetable sources in one collapsible list (Education Office `docs.google.com` sheets, official `corsidilaurea.uniroma1.it` timetable link, and `sapienzastudents.net` timetables).
- **Contextual shortcuts**: **Study rooms** (`sapienzastudents.net/rooms/` under *Services and opportunities*), Faculty I3S **Programme calendar** (under *Attendance*), direct **Educational pathway** (`study-plan` under *Course information*), and a lightweight direct YouTube link to the `#IoScelgoSapienza` presentation video instead of a heavy embedded iframe.
- **Local Lecturer Link Rewriting**: links pointing to official lecturer pages inside course pages are automatically rewritten to point to their fast local counterparts on **sapienzafeed**, keeping theme and font preferences consistent.

### Mirror, Service Continuity & Performance

- **Continuity during outages or maintenance**: every page is statically generated, version-controlled in Git, and served via GitHub Pages CDN. When `corsidilaurea.uniroma1.it` is slow, undergoing maintenance, or temporarily down, course info, contacts, announcements, and lecturer noticeboards remain accessible. Moreover, if a network error occurs during scraping, the script avoids overwriting existing index pages so the mirror stays intact.
- **Significantly faster and leaner**: the official portal runs on **Drupal 7** with **Bootstrap**, **jQuery 2.2.4**, **FontAwesome**, legacy polyfills (`html5shiv`, `respond.js`, `modernizr`, `css3-mediaqueries`), and embedded YouTube iframes. **sapienzafeed** eliminates server-side rendering, database queries, heavy frameworks, and cross-origin embeds, serving pure static HTML, modular CSS, and vanilla JavaScript:

| Metric (measured on desktop) | `corsidilaurea.uniroma1.it` | `sapienzafeed` |
| :--- | :---: | :---: |
| **Frontend stack** | Drupal 7 + Bootstrap + jQuery 2.2.4 + legacy polyfills | Static HTML5 + pure CSS + vanilla JS |
| **HTTP requests (Course homepage)** | **46** requests (11 CSS, 26 JS + YouTube iframe) | **8** requests (2 CSS, 5 JS, 1 HTML, ~110 KB uncompressed) |
| **HTTP requests (Lecturer page)** | **47** requests | **7** requests (2 CSS, 3 JS, HTML + `common.html`, ~82 KB) |
| **Search experience** | Multi-page navigation / reloads | **Instant client-side filtering** (with singular/plural stemming and word-order-independent lecturer search) |
| **Availability during Sapienza downtime** | Unavailable | **Available** (static mirror on GitHub Pages CDN) |

---

## Automated Update Workflows

Mirror synchronization and Telegram notifications are fully automated through two scheduled **GitHub Actions** workflows (both can also be triggered manually via `workflow_dispatch`):

| Workflow | File | Schedule | What it updates & notifies |
| :--- | :--- | :---: | :--- |
| **Update Course Pages** | [`.github/workflows/update-course-pages.yml`](.github/workflows/update-course-pages.yml) | **Every 10 minutes** (`*/10 * * * *`) | Runs `scrape-course-pages.py` across all 6 configured degree courses (IT and EN where available), updating homepages, metadata, featured & full announcements, presentation, objectives, career opportunities, orientation, international experiences, organization, quality, enrollment (`apply`), contacts, *Sapienza for you*, extracted *Attendance* subsections, and course teachers. Detects new/edited announcements via SHA-256 content fingerprinting (`detect-course-announcement-updates.py`), commits granular updates, and sends/updates deduplicated alerts on `@SapienzaFeed`. |
| **Update Professor News** | [`.github/workflows/update-professor-news.yml`](.github/workflows/update-professor-news.yml) | **Every 10 minutes** (`*/10 * * * *`) | Syncs the professor list (`professors.json`) from `sapienzastudentsnetwork.github.io` without dropping previously tracked lecturers (`scrape-professors.py`), then runs `scrape-professor-news.py` to refresh profile details, noticeboards, office hours, CVs, and optimized teaching tables across deduplicated `common.html` files, localized `it`/`en` pages, and lecturer directories. Before alerting Telegram, `should-notify-professor-news.py` verifies that visible noticeboard text or URLs actually changed (suppressing pure HTML/reordering noise and temporary upstream disappearances) and attaches a direct GitHub diff link. |

> *Note: GitHub Actions scheduled (`cron`) runs may occasionally experience minor queuing delays depending on GitHub infrastructure load.*
