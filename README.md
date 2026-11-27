# ProHomeLab theme for authentik

[По-русски](README.ru.md)

A graphite theme for authentik based on the ProHomeLab brandbook 2.2. The sign-in form uses an amber primary button, mint focus states, and a narrow cyan–mint–lime accent. The theme uses Geologica for text and JetBrains Mono for code.

![ProHomeLab demonstration background](assets/prohomelab-auth-bg-3d-left.jpg)

## Compatibility

The CSS was written against authentik 2026.8.5. The sign-in page was tested at desktop and mobile widths on that version. Changes to the application library and Admin interface are included. Verify those screens on your installation. Authentik supports brand-level Custom CSS from 2025.4.0, and this stylesheet targets 2026.8.5.

## Install

1. In the Admin interface, open **System → Brands** and edit the brand for your sign-in domain.
2. In **Branding settings → Custom CSS**, paste the entire contents of [prohomelab-authentik.css](prohomelab-authentik.css) and save.
3. For the demonstration layout, open the authentication flow under **Flows and Stages → Flows** and set **Appearance settings → Layout** to **Sidebar right**. Use your own left-aligned background, logo, and favicon in the brand settings. This repository's [assets](assets/) show the corresponding ProHomeLab visuals.
4. The palette is designed for dark mode. To set it as the brand default, add the following to the brand's **Attributes**, preserving any existing keys.

   ```yaml
   settings:
     theme:
       base: dark
   ```

5. Open the sign-in page in a private window and check the form at desktop and mobile widths.

See the authentik docs for [Brands](https://docs.goauthentik.io/customize/branding/), [file uploads](https://docs.goauthentik.io/customize/files/), and [flow layouts](https://docs.goauthentik.io/customize/interfaces/flow/).

## Customize

The `--phl-*` variables at the top of the CSS control the palette and other design values. Start with `--phl-ui` for the mint accents, `--phl-amber` for the primary button, and `--phl-card-bg` for the sign-in panel.

The stylesheet loads fonts from Google Fonts. For a deployment without external font requests, serve the font files locally and replace the two `@import` statements with `@font-face` rules. The stylesheet uses internal PatternFly selectors and variables, so recheck the sign-in page and the Admin interface after upgrading authentik.

## License

The CSS and documentation are available under the [MIT License](LICENSE). The ProHomeLab logos, favicon, and backgrounds in [assets](assets/) are included for demonstration and retain all rights under [their own notice](assets/NOTICE.md). Use your own branding for deployments.
