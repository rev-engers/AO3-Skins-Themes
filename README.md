A Frutiger Aero site skin for [Archive of Our Own](https://archiveofourown.org).

This theme works for desktop, tablet, and mobile, and has an additional skin for tags.

## Features

- **Glass window layout:** the whole site sits in one Aero window with a title bar, tab bar and frosted body.
- **Readable everywhere:** story text uses each device's own system font (San Francisco, Segoe UI or Roboto) at a comfortable line length.
- **Colour-coded tags:** warnings, relationships, characters, fandoms and additional tags each have their own glass pill colour.
- **Compact work cards:** stats sit in a tidy grid. On phones and tablets they show as icons.
- - **Optional pixel font:** headings and tags use DotGothic16 if you have it installed (see below).
- **Mobile friendly:** every button and page number is at least 44px tall, nothing scrolls sideways, and text boxes don't trigger zoom on iPhone.

## Files

| File | What it does | AO3 media setting |
|---|---|---|
| `skins/aerocore-main.css` | The base skin. Install this last. | all |
| `skins/aerocore-tags.css` | Tag pills, tag pages, tag cloud, fandom lists | all |
| `skins/aerocore-tablet.css` | Layout for screens up to about 990px | `only screen and (max-width: 62em)` |
| `skins/aerocore-mobile.css` | Layout for phones | `only screen and (max-width: 42em)` |

## Install

You need an AO3 account. Site skins only change how AO3 looks for you.

1. Go to **Dashboard → Skins → My Site Skins → Create Site Skin**.
2. Create these three skins first, each as a new site skin. Paste in the CSS, then open **Advanced** and set **Media**:
   - **AeroCore Tags:** paste `aerocore-tags.css`.
   - **AeroCore Tablet:** paste `aerocore-tablet.css`. Media: `only screen and (max-width: 62em)`.
   - **AeroCore Mobile:** paste `aerocore-mobile.css`. Media: `only screen and (max-width: 42em)`.
   - **AeroCore Main:** paste `aerocore-main.css`.
3. Create **AeroCore** (the main skin) and paste `aerocore-base.css`. Under **Advanced**:
   - **What it does:** `Add on to archive skin`
   - **Parent skins**, in this order:
     1. AeroCore Main
     2. AeroCore Tags
     3. AeroCore Tablet
     4. AeroCore Mobile
4. Save the main skin, then click **Use**.

## Optional: pixel font

Headings and tags are set to use **DotGothic16**. AO3 doesn't let skins load web fonts, so you only see it if the font is installed on your device. Everyone else sees their normal system font, and nothing breaks.

- **Mac:** download [DotGothic16 from Google Fonts](https://fonts.google.com/specimen/DotGothic16), open the file and click **Install Font**. Then quit and reopen your browser.
- **Phones, or browsers where you can't install fonts:** install the [Stylus](https://add0n.com/stylus.html) extension and add a style for `archiveofourown.org` containing:

  ```css
  @import url('https://fonts.googleapis.com/css2?family=DotGothic16&display=swap');
  ```

  This loads the font from Google's servers on every visit.

## Known limits

- **Images load from other sites.** The icons come from jsDelivr and the leaves from the Frutiger Aero Archive. If either site goes down, those images won't show. Smaller copies of the leaves are in `assets/` if you'd rather host them yourself: upload them somewhere and swap the two `foregrounds_` links in `aerocore-main.css`.
- **AO3 only allows some CSS.** It rejects properties such as `gap` and `break-inside`, so the skin spaces everything with margins. If AO3 shows a warning when you save, please open an issue with the exact message.
- **Not every AO3 page has been styled by hand.** Pages that aren't covered fall back to AO3's own styling, which is why the main skin needs **Archive 2.0** as a parent.
- **Tab icons follow AO3's current menu order** (Fandoms, Browse, Search, About). If AO3 reorders the menu, the icons will move with the positions.


## Credits

AeroCore wouldn't exist without these resources:

- **Icons:** [Silk icon set](http://www.famfamfam.com/lab/icons/silk/) by Mark James, licensed under [Creative Commons Attribution 2.5](https://creativecommons.org/licenses/by/2.5/). Served through [jsDelivr](https://www.jsdelivr.com/) from the `famfamfam-silk` npm package.
- **Leaf foregrounds:** images 106 and 139 from the [Frutiger Aero Archive foreground collection](https://frutigeraeroarchive.org/resources/foregrounds.html). These are community-collected resources, and their original creators are not listed on the archive.
- **Aero styling:** the sky gradient, glossy tab bar, pressed-tab state and glass panels are adapted from [PetoKrisa/frutiger-aero-css](https://github.com/PetoKrisa/frutiger-aero-css).
- **Font:** [DotGothic16](https://fonts.google.com/specimen/DotGothic16) by Fontworks, licensed under the SIL Open Font License. Not included in this repository. The skin only names it.
- **Inspiration:** the Frutiger Aero homepage template by [uchyo on Postype](https://www.postype.com/@uchyo-html).
- **AO3 markup reference:** the [otwarchive source code](https://github.com/otwcode/otwarchive) by the Organization for Transformative Works, used to match AO3's page structure. No AO3 code is included.

AeroCore is a fan-made skin. It is not affiliated with or endorsed by AO3 or the Organization for Transformative Works.

## Licence

See [LICENSE](LICENSE). The licence covers the CSS in this repository only. The icons, images and font above keep their own licences and terms.
