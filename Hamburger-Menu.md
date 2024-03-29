# Introduction
> **Note**: This API is not available in Wix Editor.

A vector image used as the icon for the hamburger close button. When the users clicks the icon the hamburger menu container closes.

The following formats are supported:

* Vector images from the Media Manager: wix:vector://v1/<vector_uri>/<filename>
* Vector images from the web: http(s)://<vector image url>
* Vector XML string: <svg>...</svg>

> **Note**: [Image Buttons](https://support.wix.com/en/article/wix-editor-adding-and-setting-up-an-image-button) don't support this property.

## HamburgerMenuContainer
The hamburger menu container holds the items of an expanded [hamburger menu](https://support.wix.com/en/article/editor-x-using-hamburger-menus). It features a list of menu items that navigate to sections or pages on your site, a fullscreen overlay, and a button to close the menu.

### Introduction
> **Note**: This API is not available in Wix Editor.

The [hamburger menu](https://support.wix.com/en/article/editor-x-using-hamburger-menus) is a compact navigational component used to save space on your site. Represented by an icon and usually positioned in the corner of a site, the menu remains hidden until the user clicks on the icon. This activates the hamburger menu container to expand and reveal the menu items.

The hamburger menu container consists of a list of links that guide the user to pages on your site. It also includes a fullscreen overlay and a close button, which users can click to collapse the menu back to its hidden state.

## HamburgerOverlay
Represents the fullscreen overlay that appears when the [hamburger menu](https://support.wix.com/en/article/editor-x-using-hamburger-menus) is open.

### Introduction
> **Note**: This API is not available in Wix Editor.

The hamburger overlay is a visual component, which appears as a dark layer beneath the hamburger menu container. The overlay displays when the hamburger menu container is open. Its function is to direct user attention towards the menu items for improved navigation.

## HamburgerCloseButton
Represents the icon button that closes the [hamburger menu](https://support.wix.com/en/article/editor-x-using-hamburger-menus).

### Hamburger Close Button CSS Classes
> **Note**: This feature is only available to Wix Studio users.

You can use the classes listed below to style your `HamburgerCloseButton` elements with CSS.

For more information on styling your elements with CSS, see [Styling Elements with CSS](https://www.wix.com/velo/reference/$w/styling-elements-with-css) and the [MDN CSS reference docs](https://developer.mozilla.org/en-US/docs/Learn/CSS).

> **Important**: Element structure and undocumented class names may change without advance warning. To avoid unintended style changes to your site, select elements with the documented class names only.

`.hamburger-close-button`

Targets `hamburgerCloseButton` elements. 
For example:

```
.hamburger-close-button {
  width: 90%;
  cursor: default;
  background-color: #116dff;
}
```

`.hamburger-close-button__label`

Targets `hamburgerCloseButton` [label text](https://www.wix.com/velo/reference/$w/button/label). 
For example:

```
.hamburger-close-button__label {
  font-family: sans-serif;
  font-weight: 700;
  text-transform: lowercase;
  color: black;
}
```
  

`.hamburger-close-button__icon`

Targets `hamburgerCloseButton` [icon images](https://www.wix.com/velo/reference/$w/button/icon). 
For example:

```
.hamburger-close-button__icon {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  box-shadow: 5px 5px 10px;
}
```