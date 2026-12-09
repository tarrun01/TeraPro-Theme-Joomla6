# IRCON site template for Joomla 6

The [installation package](pkg_ircon_joomla6.zip) contains the IRCON site template and the **Sample Data – IRCON Migration** plugin. The plugin creates editable sample articles, menus, modules, and homepage slides. This package is intended for a fresh Joomla 6 installation. The main menu is named **TaraPro** in Joomla.

## Install and set the homepage

1. Sign in to a fresh Joomla 6 site as a Super User. Download [pkg_ircon_joomla6.zip](https://github.com/tarrun01/TeraPro-Theme-Joomla6/raw/main/pkg_ircon_joomla6.zip).
2. Go to **System → Install → Extensions → Upload Package File**. Upload the ZIP as downloaded.
3. Go to **System → Manage → Plugins** and enable **Sample Data – IRCON Migration**.
4. On the administrator **Home Dashboard**, click **Install** next to **IRCON Migration** in the **Sample Data** card. Let both import steps finish. If the card is missing, publish the administrator **Sample Data** module on the dashboard.
5. Open **Menus → TaraPro** and find **Home** with alias `ircon-home`. Preview it from the site before promoting it. Typical preview paths are `/ircon-home` with URL rewriting or `/index.php/ircon-home` with rewriting off. If SEF URLs are disabled, use `index.php?Itemid=<Home menu item ID>`.
6. Set that item as the default using **Actions → Home**. If Joomla reports that the current Home is checked out, close its edit screen or check in the old default Home item, then retry.
7. Open **System → Site Template Styles**, confirm the site uses the **IRCON** style, and make it the site default if you want new pages to inherit it.

Back up the files and database before running the importer on any existing site. The imported pages include sample content. Review the copy, links, branding, and contact information before publishing.

## Customize the site

| To change | Where to edit |
| --- | --- |
| Page text, headings, and article images | **Content → Articles**. Use **Source Code** in the editor when pasting custom HTML. |
| Homepage slider | **Content → Articles → Homepage Slides**. The article title supplies the small heading, the editor holds the `layer2` headline and `layer3` description, and **Images and Links** supplies the intro image and buttons. Use the category's article ordering to arrange slides. |
| Logo | Upload the file in **Content → Media**, then select it in **System → Site Template Styles → IRCON → Branding → Logo**. Set **Logo alternative text** to the company name. A trimmed horizontal image works well in the compact header. |
| Navigation | **Menus → TaraPro**. Use **Menu Heading** for a parent with no destination, then set that item as the **Parent Item** of its children. Use **Articles → Single Article** for links to individual articles. |
| Homepage sections, footer, and sidebars | **Content → Site Modules**. Filter by the relevant `ircon-` position and use **Menu Assignment** to control where modules appear. |
| Contact cards and contact form | On a Contacts page, edit the cards in the `ircon-contact-info` Custom module and the recipient under **Components → Contacts**. If the menu item opens an article, edit the cards in that article. Test the form using the site's mail configuration. |
| Search | Enable **Smart Search – Content**, run **Components → Smart Search → Index**, and assign the search module to the applicable pages. |

### Change the favicon

Replace `media/templates/site/ircon/images/favicon.ico` on your Joomla host with a valid ICO file of the same name. The template registers that URL in `templates/ircon/index.php`. To use a PNG instead, update both the registered filename and MIME type (`image/png`). Reopen the page in a private window if the browser still shows its cached icon.

### Change CSS and JavaScript

Use `media/templates/site/ircon/css/joomla.css` for overrides and `media/templates/site/ircon/js/joomla.js` for site-specific scripts. The template loads them after its original CSS and JavaScript. Keep a copy of your customized files before reinstalling or updating the package.

## Troubleshooting

- **Only the logo shows on a new page.** Check the menu item's template style and the **Main Navigation** module in `ircon-menu`. A module restricted to the imported menu items must be assigned to the new item, or to **On All Pages** if it belongs site-wide.
- **An unwanted slide-out panel appears on the right.** Unpublish the modules in `ircon-sliding-sidebar`. With that position empty, the template omits both the panel and its trigger.
- **Demo Image or Links boxes appear beside the article.** Unpublish those modules or adjust their page assignments in `ircon-sidebar-left`.
- **The browser tab says “Left Sidebar” or another old title.** Open the relevant menu item and review **Page Display → Browser Page Title**.

The [project handoff](irc.readme) records subsequent work and identifies fixes developed after the published ZIP.
