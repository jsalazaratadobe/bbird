# Locale Browser

Vendored from [scherneff/ew-locale-browser](https://github.com/scherneff/ew-locale-browser)
at commit `07d7688b34e296cd1dc68fc61a8ddc2dc8895a6b`, without forking.
The upstream `package.json` declares Apache-2.0; see [LICENSE](../../LICENSE).
The upstream runtime files and assets are copied unchanged.

## Experience Workspace registration

After the code reaches `main` and AEM Code Sync serves it, add this row to the
`library` sheet in <https://da.live/config#/jsalazaratadobe/bbird/>:

| title | path | format | icon | experience | ref |
| --- | --- | --- | --- | --- | --- |
| Locale Browser | https://main--bbird--jsalazaratadobe.aem.live/tools/locale-browser.html | | | | |

Leave `experience` blank for the default right-rail side panel and `ref` blank
so the plugin is not restricted to an editor ref. Refresh Experience Workspace
after saving, then select **Locale Browser** from the **Panels** dropdown.
Keep existing library entries unchanged.

## Dependencies and content actions

No npm runtime dependencies or build step are required. The plugin loads the DA
App SDK, Lit, Spectrum styles, and shared components from `https://da.live`.
It discovers both language-only folders (such as bbird's `/en` and `/es`) and
regional locale folders.

The upstream translation actions send page text and image alt text to public
Google Translate, with MyMemory as a fallback. Only use these actions with
content approved for those third-party services; this integration does not
invoke translation automatically.

Copy, update, publish, and stacked-view actions can change DA content or its
publication state. Stacked view creates a temporary page under
`drafts/locale-stack`. Validate the standalone simulator without using these
actions against real site content.
