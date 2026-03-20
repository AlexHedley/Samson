# Samson

A documentation theme for [Statiq Docs](https://statiq.dev/docs) based on [Docable](https://github.com/statiqdev/Docable).

## Minimum Statiq Docs Version

This theme requires Statiq Docs 1.0.0-beta.2 or later.

## Installation

Statiq themes go in a `theme` folder alongside your `input` folder. If your site is inside a git repository, you can add the theme as a git submodule:

```
git submodule add https://github.com/AlexHedley/Samson.git theme
```

Alternatively you can clone the theme directly:

```
git clone https://github.com/AlexHedley/Samson.git theme
```

Once inside the `theme` folder, Statiq will automatically recognize the theme. If you want to tweak the theme you can edit files directly in the `theme` folder or copy them to your `input` folder and edit them there.

## Settings

### Global

These are theme-specific settings and can be set in a settings file (in addition to any Statiq Docs settings or [Statiq Web settings](https://statiq.dev/web/configuration/settings)).

- `SiteTitle`: The title of the site. This should be defined regardless of whether `Logo` is because it's used for the page title, alt attributes, etc.
- `Logo`: The logo file to use in the navigation bar (include a leading slash if providing a relative path). If not provided, the `SiteTitle` will be used.
- `EditRoot`: The root link to use for editing pages, usually set to a value like `https://github.com/org/repo/edit/develop/input` (do not use a trailing slash).

### Colors

The following settings control the color scheme of the theme. For any that are not defined, the default Bootstrap values will be used.

- `sass-blue`
- `sass-indigo`
- `sass-purple`
- `sass-pink`
- `sass-red`
- `sass-orange`
- `sass-yellow`
- `sass-green`
- `sass-teal`
- `sass-cyan`
- `sass-primary`
- `sass-secondary`
- `sass-success`
- `sass-info`
- `sass-warning`
- `sass-danger`
- `sass-light`
- `sass-dark`

Note that because these variables are injected at the top of the Bootstrap Sass definitions, and their order is undefined, they cannot use other variables in their value and must contain explicit values. If defining as a hex color code from a YAML settings file, you also need to surround the value in quotes since the `#` symbol designates a comment in YAML.

### Fonts

The following settings control the fonts in use by the theme. Note that values here should be enclosed in single quotes, for example `'Roboto Mono'`. You can specify fallback fonts by using commas, for example `'Roboto Mono', monospace`. For any that are not defined, the Roboto family of fonts will be used.

- `sass-font-family-sans-serif`
- `sass-font-family-serif`
- `sass-font-family-monospace`

To include a different set of font resources, you can change the setting `FontLink` to a Google Fonts (or other) URL for use in a `<link>` element in the header. Otherwise, you can also include any font resources you want in a `_Head.cshtml` override file in your input directory (in which case you'll likely want to set `FontLink` to an empty string to avoid including the default set of fonts in addition to yours).

## Page

These can be set in front matter, a sidecar file, etc. (in addition to any [Statiq Web settings](https://statiq.dev/web/configuration/settings)).

- `EditLink`: A more specific editing link that overrides `EditRoot` if needed.
- `ShowInNavigation`: Set to `false` to hide the page in the top navigation.
- `NavigationTitle`: The title of a page when displayed in the navigation, otherwise the normal title will be used.
- `BreadcrumbTitle`: The title of a page when displayed in the breadcrumbs, otherwise the normal title will be used.

## Partials

Replace or copy any of these Razor partials in your `input` folder to override sections of the site:

- `_Head.cshtml`: Additional content in the `<head>` element.
- `_Scripts.cshtml`: Additional content at the bottom of the `<body>` element.
- `_Splash.cshtml`: Additional content at the top of each page just under navigation.
- `_Navigation.cshtml`: The top navigation bar.
- `_LeftNavigation.cshtml`: Additional content to the left of the navigation bar (next to the logo).
- `_RightNavigation.cshtml`: Navigation items to the right of the navigation bar.
- `_ExtraNavigation.cshtml`: Additional content to the far right of the navigation bar.
- `_Footer.cshtml`: The page footer.
- `_Sidebar.cshtml`: The left sidebar.
- `_SidebarItem.cshtml`: An individual item in the left sidebar.
- `_RightSidebar.cshtml`: The right sidebar (table of contents).
- `_Breadcrumbs.cshtml`: The breadcrumb navigation.
- `_Title.cshtml`: The page title.
- `_ChildPages.cshtml`: Child pages at the bottom of content.
- `_ChildPagesItem.cshtml`: An individual child page item.

## Index Page

You should provide your own `index.cshtml` or `index.md`.

## Xrefs

Xrefs for API pages are prefixed with `api-`.
