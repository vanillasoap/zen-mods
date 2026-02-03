### Name
Hide Sidebar Favicons

### Description
Removes site icons from sidebar tabs for a cleaner list.

### Homepage
https://github.com/vanillasoap/zen-mods/hide-sidebar-favicons

### Image
https://raw.githubusercontent.com/vanillasoap/zen-mods/hide-sidebar-favicons/main/image.png

### Type
* JSON Color Theme

### Theme Styles
```css
@-moz-document url("chrome://browser/content/browser.xhtml") {
  @media (-moz-bool-pref: "mod.hide_sidebar_favicons.enabled") {
    .tabbrowser-tab:not([pinned]) .tab-icon-stack .tab-icon-image {
      display: none !important;
    }
    @media (-moz-bool-pref: "mod.hide_sidebar_favicons.hide_pinned") {
      .tabbrowser-tab[pinned] .tab-icon-stack .tab-icon-image {
        display: none !important;
      }
    }
    @media (-moz-bool-pref: "mod.hide_sidebar_favicons.compact") {
      .tabbrowser-tab:not([pinned]) .tab-icon-stack {
        width: 0 !important;
        min-width: 0 !important;
        padding: 0 !important;
        margin: 0 !important;
      }
    }
  }
}
