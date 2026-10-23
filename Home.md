# Selldone Page Builder

![Selldone Page Builder](https://raw.githubusercontent.com/selldone/pagebuilder/main/_docs/images/banner-page-builder-app.jpg)

**Selldone Page Builder** (`@selldone/page-builder`) is the open-source, in-line visual page builder of
[Selldone®](https://selldone.com) Business OS. It is a Vue 3 + Vuetify 3 library with two modes: an **editor** that
merchants use to design landing pages, popups and menu pages, and a **viewer** that storefronts use to render those
pages for customers. Every page is stored as structured JSON, so it is easy to save, version, generate and migrate.

## Start here

- New to the package? Read [Getting Started](Getting-Started).
- Setting up a storefront or a dashboard screen? Read [View and Edit Modes](View-and-Edit-Modes).
- Need image and video uploads in the editor? Read [Upload Handlers](Upload-Handlers).
- Storing, generating or migrating pages? Read [Page JSON Structure](Page-JSON-Structure) and [AI-Friendly JSON](AI-Friendly-JSON).

![Selldone Page Builder editor](https://raw.githubusercontent.com/selldone/pagebuilder/main/_docs/screenshots/selldone-page-builder-1.png)

## Page map

| Page | What you'll learn |
|---|---|
| [Getting Started](Getting-Started) | Prerequisites, install, register the builder and render a first page |
| [View and Edit Modes](View-and-Edit-Modes) | `SetupPageBuilder`, `PageHyper` lazy loading, `LandingRender`, `LPageEditor` props, events and shortcuts |
| [Upload Handlers](Upload-Handlers) | `server.uploadImageUrl` / `uploadVideoUrl`, `page` / `popup` / `menu` models, upload response format |
| [Page JSON Structure](Page-JSON-Structure) | Page content, sections, the element tree, page style, custom CSS, `.landing` export files |
| [Sections and Elements](Sections-and-Elements) | The 26 built-in sections, X elements, raw HTML and Vue code sections |
| [AI-Friendly JSON](AI-Friendly-JSON) | Building pages from code or AI output, `aiAutoFillFunction`, `aiPageGenerateFunction` |
| [FAQ](FAQ) | Answers to common questions and troubleshooting |

## What you get

- A visual editor with drag-and-drop sections, in-place text editing, a style panel, undo/redo, hierarchy view, custom CSS, SEO and page statistics.
- A renderer that turns saved JSON into a responsive Vuetify page, with scroll animations and behavior heatmaps.
- Ready-made sections for heroes, text, images, galleries, product listings, blogs, forms and embedded pages.
- A predictable JSON format that software can produce and update.

## Where it fits

The Page Builder connects the Selldone dashboard (where pages are designed) with the
[Storefront](https://github.com/selldone/storefront) (where pages are shown). It depends on
[Core](https://github.com/selldone/core) for models, the [Storefront SDK](https://github.com/selldone/storefront-sdk)
for live shop data, and [Components](https://github.com/selldone/components) for shared UI.

[![Selldone open-source ecosystem](https://raw.githubusercontent.com/selldone/.github/main/profile/assets/selldone-ecosystem.jpg)](https://github.com/selldone#ecosystem)

## Related projects

| Project | Documentation |
|---|---|
| [Storefront](https://github.com/selldone/storefront) | [Storefront wiki](https://github.com/selldone/storefront/wiki) |
| [Components](https://github.com/selldone/components) | [Components wiki](https://github.com/selldone/components/wiki) |
| [Storefront SDK](https://github.com/selldone/storefront-sdk) | [Storefront SDK wiki](https://github.com/selldone/storefront-sdk/wiki) |
| [Backoffice SDK](https://github.com/selldone/backoffice-sdk) | [Backoffice SDK wiki](https://github.com/selldone/backoffice-sdk/wiki) |
| [Core](https://github.com/selldone/core) | [Core wiki](https://github.com/selldone/core/wiki) |
| [CLI](https://github.com/selldone/cli) | [CLI wiki](https://github.com/selldone/cli/wiki) |
| [Translate](https://github.com/selldone/translate) | [Translate wiki](https://github.com/selldone/translate/wiki) |

## Next steps

- [Getting Started](Getting-Started)
- [Repository README](https://github.com/selldone/pagebuilder#readme)
- [All Selldone repositories](https://github.com/selldone)
