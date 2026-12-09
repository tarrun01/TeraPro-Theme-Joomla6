# IRCON Joomla 6 project handoff

This is a technical reconstruction of the project conversation for a future
maintainer or AI. It covers the implementation, decisions, troubleshooting,
and remaining work. It omits the verbatim chat, private paths and account
details, and original attachments. Paths in this file are workspace-relative
unless labeled as Joomla host paths.

## Project state on 10 December 2026

| Location | What it contains | How to use it |
| --- | --- | --- |
| GitHub `main` | Fresh-install package version 1.1.0, setup guide, and this handoff | Use the ZIP to reproduce the original migration baseline. |
| Original workspace | Capture, source, package tooling, later patches, and article examples | Use this for maintenance and future package builds. |
| Joomla host | Installed template, database-backed content, uploaded media, and manually applied site edits | Inspect the current host copy before proposing or applying a live change. |

The user wanted a **fresh Joomla install** and requested that the old demo name
remain only as the main menu label in the administrator. They prefer setup through
Joomla and narrowly scoped changes to custom files. They use Git over SSH for this
repository. Subsequent work often supplied ready-to-paste markup and host file
paths, so a chat answer by itself does not establish that a patch was deployed.

## 1. Starting point and migration

The original source was an HTTrack mirror in drupal-template2/, with TaraPro
page captures, aggregated CSS, images, scripts, and fonts. The goal was a
fresh Joomla 6 site editable through native Articles, Site Modules, menus,
Contacts, Smart Search, tags, and categories. The source supplied visual
assets and sample content. Live Drupal form endpoints, account records, and
mail settings were outside the migration.

Implementation is in `joomla-migration/` in the original workspace.

```text
  template/                 PHP layout, overrides, and frontend assets
  importer/                 Sample Data plugin and extracted content
  tools/extract.py          Converts the capture to importer data
  tools/package.sh          Builds the Joomla extensions and package
  route-inventory.json      Original paths for redirect planning
  MIGRATION.md, TESTING.md   Installation details and recorded checks
```

The importer uses Joomla models and native database records. It runs in two
steps, first creating content and routes, then modules and slides. The home
page is a Single Article route with an Articles module for the hero and
Custom modules for homepage sections. The original carousel and styles
were adapted to work without Drupal.

Early TaraPro packages went through troubleshooting for a blank-looking
homepage and missing slider content. The requested fresh-install package
uses IRCON naming across the admin interface, with TaraPro retained as the
main menu display name. Its menu key is ircon-main and Home alias ircon-home.
The resulting package is pkg_ircon_joomla6.zip, version 1.1.0. The template
and sample-data plugin are bundled as two child extensions. The published
ZIP was originally pushed to main over Git SSH in commit 7ecefae.

Fresh local Joomla 6.2.0 testing recorded a successful two-step import,
idempotent reruns with 31 modules and three slides, and a crawl of 73 pages,
99 asset URLs, and 148 internal links. See TESTING.md in the workspace for
details. These checks apply to the package at that stage. Production mail,
redirects, and sitemap were left for deployment validation.

## 2. Joomla admin and template behavior

- Blank or incomplete front page: Install the combined ZIP, enable the
  migration plugin, run Sample Data, and make the imported Home the default.
  Check in the existing default Home if Joomla reports a checkout conflict.
- Missing nav on new pages: Check the IRCON style and assignments of Main
  Navigation (ircon-menu), search (ircon-search), and other shared modules.
  Demo Image and Links modules belong to ircon-sidebar-left.
- Browser title: Review the menu item's Page Display settings. Navigation
  parents such as Company can be Menu Heading items with child menu links.
- Logo: Branding → Logo in the IRCON site template style. The header brand
  link resolves the current language's default Joomla menu Itemid.
  Favicon comes from media/templates/site/ircon/images/favicon.ico.
- Right drawer: Unpublish modules in ircon-sliding-sidebar to remove the
  drawer and its trigger across screen sizes. This is distinct from the
  main mobile navigation.
- Contact: Reach us may open a Single Article or a Single Contact. The
  Contacts override renders ircon-contact-info modules before the native
  form. Corporate and registered office cards can be separate groups.
- Hero: Homepage Slides contains separate articles. In the IRCON override
  the title becomes layer1, the editor supplies layer2/layer3, the intro
  image supplies the artwork, and article links supply the buttons.
  Layer1 enters from the right at 0.8 s, layer2 from above at 2 s, and
  layer3 from below at 3 s. Optional layers 4–6 enter at 4–6 s. All share an
  approximately 0.8 s transition and depend on .tns-slide-active.
- A mobile-only headline inside the carousel can combine layer2 and
  mobile-welcome. A separate headline above the carousel needs a standalone
  animation. A desktop blank strip can be the empty slider-text wrapper.
  Before hiding the wrapper, check whether it also contains other copy or
  buttons that should remain visible.

## 3. Later fixes and live-site customizations

The published ZIP is the original fresh-install baseline. Later source
patches, article snippets, and host edits were handled separately. This
GitHub repository contains the ZIP and handoff documents. The full source
and working artifacts are in the original workspace. Treat a patch as
unconfirmed on the live site unless deployment is independently verified.

- Breadcrumbs: The original override drew separators only after linked
  items, so Company and About Us ran together. The later override at
  template/html/mod_breadcrumbs/default.php draws separators after every
  intermediate crumb and gives aria-current only to the final crumb.
  Local PHP rendering verified Home › Company › About Us.
- Header menu: Desktop CSS holds the submenu plus on the same line as its
  label. Mobile CSS aligns plus buttons on the right with a 44 px tap
  area, indents deeper items, and initially collapses submenus based on
  aria-expanded. The original JS closed the parent when opening Domestic
  under Projects. The later mobile handler in template/media/js/joomla.js
  intercepts that click, closes sibling branches, and keeps ancestors open.
  The handler logic was tested locally.
- Home PNG: The later template/html/mod_menu/default.php reads Link Image
  and Add Menu Title for the default Home item. The icon keeps an accessible
  name even when the title is hidden. CSS in the live customization enables
  white on desktop hover/focus and white in the dark mobile drawer.
- Page title: The base mobile CSS disabled the angled title background.
  A mobile override restores it and reserves 16 px for the angled edge.
- Header sizing: The old fixed 320 × 100 px image dimensions distorted
  logos. Iterations used proportional sizing and smaller padding. A
  flex-start experiment pulled the desktop navigation left and was reverted.
  Latest workspace copy is output/header-logo/joomla.css, based on the
  last full stylesheet shared. It restores right alignment and caps the
  desktop logo box at 240 × 60 px with object-fit: contain. Its live
  layout has not been independently verified. Compare with current hosting
  before replacing a stylesheet since the host may have newer edits.
- Utility bar: The template already has a keyboard skip link and
  ircon-toolbar-social above the header. A slim bar for skip, accessibility,
  and language controls was discussed. BHASHINI and Google translation
  options were discussed. No provider or utility bar was implemented here.

## 4. Article content and reusable components

Most later content was delivered as Joomla editor HTML/CSS examples for the
site owner to paste. Placeholder links and image paths were intentionally
left for the site owner. Do not assume those articles or uploads are in the
fresh package.

- About Us, Vision and Mission, Board of Directors, and Key Executives:
  banner, simple paragraphs, and portrait cards. Use consistent photo boxes
  and object-fit instead of forcing image dimensions. Social placeholder
  icons were removed on request. A resized About Us banner is under
  output/imagegen/ in the workspace.
- Project galleries: Shared .dst-gallery CSS supplies the responsive grid
  and staggered animation. Use .dst-gallery--single for NDRF, the
  two-column modifier for SVSU or the laboratory photos, and the base grid
  for DST. Photos link to the full image. Optional hover captions and zoom
  reuse the same CSS, with keyboard focus and reduced-motion support.
- Annual Report: output/annual-reports/ contains the final 28-row HTML and
  search assets. Keep the existing titles, dates, and PDF URLs when
  changing the UI. The form starts hidden and annual-reports.js reveals
  it after attaching the filter. The template asset manifest does not
  register that standalone script. Append it to the live joomla.js or
  register it explicitly. Search matches the title and displayed year.
- Board Committees, CSR Activity, and tender articles have examples under
  output/. CSR Activity aligns grouped years and amounts vertically.
  Archived Tenders reuses Active Tenders styling with an Archived status.
  The Active E-Tenders article is a link to the procurement portal.
- MFC: Responsive directory with 14 locations with budget hotels and
  10 without. Three of the latter entries carry RLDA handover notes.
- Consultancy projects: Native details/summary accordions with short
  labels and full descriptions. The article lists supplied in chat cover
  22 projects, a separate 23-project list, and seven Myanmar consultancy
  projects. The opening promotional paragraph was removed on request.
- CSR Projects for Clients: Gwalior Village scope and 43 historical works
  grouped into five expandable categories with scrollable tables.
- Clients and Foreign Clients share the same responsive logo-card grid.
  Link and logo paths are editable. The old Clients screenshot paired a
  Ministry of External Affairs logo with the DST label. Verify the logo
  choice before publishing.
- RTI: Draft articles cover officials, public documents, citizen facilities,
  duties, and fees. The fee article uses fee rules from the official
  2012 notification and links to the superseded 2005 rules as historical
  material. See the official notification at
  https://dopt.gov.in/sites/default/files/RTIRules_2012_English_0.pdf.

## 5. Continuing the work

For a new install, follow README.md. For subsequent package releases, make
source changes in joomla-migration/, rebuild and validate on a fresh staging
instance before publishing a revised ZIP. When troubleshooting a customized
site, obtain the current hosted file or page before assuming the ZIP and
local copies match. Validate phone and desktop widths, keyboard navigation,
the default Home route, sidebar module assignments, and article PDF links.

## 6. Implementation details for maintainers

### Build inputs and generated files

The original capture is under `drupal-template2/demo2.drupar.com/tarapro/`.
It includes repeated page captures and captured error pages. The migration inventory
records 144 page snapshots and 53 unique Drupal nodes. Several assets saved with
an HTML extension were actually WOFF2 fonts. `tools/extract.py` processes captured
content and assets for the importer. The runtime data is in
`joomla-migration/importer/data/content.json`. Source routes and their planned
redirects are tracked separately in `joomla-migration/route-inventory.json`.

The package manifest in `joomla-migration/package/pkg_ircon.xml` installs a site
template with ID `ircon` and a plugin with ID `ircon` in the `sampledata` group.
From the source workspace, run `sh joomla-migration/tools/package.sh` to ZIP each
extension, embed both in the parent package, and write the three archives into
`joomla-migration/dist/`. This builds from the current source tree, so compare the
source and release contents before publishing a new version. Save a copy of the
known-good archive before rebuilding at the same filename.

### Import order and recovery

The importer entry point is
`joomla-migration/importer/src/Extension/SiteImport.php`. It requires the
administrator application, a Super User, and the installed IRCON template style.
A lock under Joomla's cache directory prevents concurrent imports.

1. Step one copies content media into `images/ircon/`, creates categories,
   tags, articles, a Contact, and the site menu, then resolves article route
   placeholders against the created menu IDs.
2. Step two checks the media, slide category, and existing article/menu targets,
   then creates the modules and slide articles. Modules are identified by their
   position, type, client, and import note or title. Slides use stable aliases
   `homepage-slide-1` through `homepage-slide-3`.
3. A failed import attempts to remove records created during that run in
   reverse order and removes the media directory only if that run created it.
   If cleanup is incomplete, follow the reported restore instructions before
   retrying. An earlier menu with the same display title and a different
   internal key is also grounds to use a fresh installation.

Joomla's native nested tables can commit database transactions while managing
locks. The importer therefore tracks the records it creates for cleanup. On a
customized production site, restore the pre-import files and database for a full
rollback. Treat reruns as importer recovery, not as a way to deploy cosmetic fixes
or refresh customized content.

### Source-to-host file map

| Source under `joomla-migration/template/` | File on Joomla host | Responsibility |
| --- | --- | --- |
| `index.php` | `templates/ircon/index.php` | Header, module-position checks, home URL, favicon, skip link, and layout containers. |
| `joomla.asset.json` | `templates/ircon/joomla.asset.json` | Asset dependencies and loading order. |
| `html/mod_menu/default.php` | `templates/ircon/html/mod_menu/default.php` | Menu tree, submenu buttons, and later Home PNG support. |
| `html/mod_breadcrumbs/default.php` | `templates/ircon/html/mod_breadcrumbs/default.php` | Breadcrumb trail and current-page semantics. |
| `html/mod_articles/hero.php` | `templates/ircon/html/mod_articles/hero.php` | Converts Homepage Slides articles into carousel slides. |
| `html/com_contact/contact/default.php` | `templates/ircon/html/com_contact/contact/default.php` | Contact info modules and native contact form. |
| `media/css/joomla.css` and `media/js/joomla.js` | `media/templates/site/ircon/css/joomla.css` and `media/templates/site/ircon/js/joomla.js` | Joomla-specific overrides and site behavior, loaded after the original bundles. |

The full customized CSS in `output/header-logo/joomla.css` has separate history
from the template's source stylesheet. It was produced from a user-pasted host
snapshot and includes article and menu overrides. Preserve changes added on the
host since that snapshot by comparing files before uploading.

## 7. Troubleshooting playbook

### Header and menu

- For horizontal overflow, inspect the logo image and its wrapper separately.
  The wrapper can reserve more room than the visible artwork, while transparent
  pixels in the PNG can add apparent spacing. Inspect the total width of all menu
  items at the failing viewport. A compact logo may still leave too little room
  for the full desktop menu on a narrow laptop.
- The base header uses flex alignment with `space-between`. Lowering
  `column-gap` only reduces the minimum. Switching the whole header to
  `flex-start` moved all navigation left and was reverted. Validate the logo,
  menu position, and last control together at the intended widths.
- The homepage brand logo and the Home menu icon are separate. Home's PNG uses
  Link Image and Add Menu Title in the menu item. The updated override supplies
  an accessible name when it renders the PNG alone. If the dark PNG is invisible
  on the dark drawer, check the scoped mobile filter. Desktop hover and focus
  have their own rule scoped to the menu icon.
- For nested touch menus, test **Projects → Domestic → a child link**. Then
  switch between siblings and close/reopen the drawer. Check that parent branches
  stay open, links remain tappable, and the CSS and JavaScript agree on
  `aria-expanded`. Test keyboard focus and Escape separately.

### Slider and reports

- For missing artwork, check **Intro Image** in the relevant slide article and
  the Articles module's menu assignment. Reordering or renaming the display
  title is a Joomla content edit. Preserve the stable alias if relying on
  importer recovery.
- For a mobile-only headline, put `layer2 mobile-welcome` on the existing
  slide heading. Outside a slide, the carousel never applies
  `.tns-slide-active` to the heading's ancestor, so use a standalone mobile
  animation there. If removing the desktop text leaves a strip, inspect the
  wrapper padding and any other content inside the wrapper.
- The Annual Report search form starts with the Boolean `hidden` attribute.
  The initializer must find the search input and status element before it
  attaches the submit listener and reveals the form. If the box is absent,
  verify the script is actually served on that page and check for browser
  errors. Typing a year and submitting should filter by visible title and
  year. Clearing the input restores the rows. Preserve every report's
  existing destination and title while debugging.

### What to verify before publishing

- Check the default Home route, brand logo link, menu modules on new articles,
  and breadcrumbs with an unlinked parent.
- Check narrow phones, the 768 px menu transition, and desktop widths for
  clipping. The latest header experiment was verified by stylesheet diff only.
- Check mobile galleries and expandable article lists, report search, document
  links, and contact-form mail delivery on the target host.
- Check for newer hosted edits before replacing CSS or PHP. No utility bar or
  translation provider was deployed as part of the documented work.
