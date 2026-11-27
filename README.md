# ProHomeLab theme for authentik

[По-русски](README.ru.md) · [Screenshots](#screenshots) · [Installation](#installation) · [License](#license)

A graphite theme for authentik based on the ProHomeLab brandbook 2.2.

**Compatibility.** The CSS targets **authentik 2026.8.5**. The sign-in page was tested at desktop and mobile widths. The CSS also styles the application library and parts of the Admin interface. Check those screens after installing or upgrading. Brand-level Custom CSS is available from authentik 2025.4.0.

## Features

- A graphite sign-in panel with an amber primary button, mint focus indicators, and a thin cyan–mint–lime accent.
- A right-sidebar sign-in layout that leaves room on the left for your background artwork.
- Geologica for interface text and JetBrains Mono for code.
- CSS variables for colors, corner radii, and panel opacity.

## Screenshots

### Sign-in page

![The ProHomeLab sign-in page with branded artwork on the left and an amber sign-in button on the right](assets/screenshots/sign-in.png)

<details>
<summary>Application dashboard</summary>

![The authentik application dashboard with the ProHomeLab palette](assets/screenshots/application-dashboard.png)

</details>

<details>
<summary>Admin interface · Brands</summary>

![The Brands page in the authentik Admin interface with the ProHomeLab palette](assets/screenshots/admin-brands.png)

The Brands screenshot shows authentik 2026.8.6.

</details>

## Installation

1. In the Admin interface, open **System → Brands** and edit the brand for your sign-in domain.
2. In **Branding settings → Custom CSS**, paste the entire contents of [prohomelab-authentik.css](prohomelab-authentik.css) and save.
3. For the demonstration layout, open the authentication flow under **Flows and Stages → Flows** and set **Appearance settings → Layout** to **Sidebar right**. Use your own left-aligned background, logo, and favicon in the brand settings. The [assets folder](assets/) contains the ProHomeLab examples.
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

The CSS and documentation are available under the [MIT License](LICENSE). The ProHomeLab logos, favicon, and backgrounds in [assets](assets/) are included for demonstration and retain all rights under [their own notice](assets/NOTICE.md). The screenshots illustrate the installed theme. Third-party logos shown in them belong to their respective owners. Use your own branding for deployments.

Developed by [ProHomeLab](https://prohomelab.com/).
