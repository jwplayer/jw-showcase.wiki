**Important:** These instructions are only relevant if you are building from the JW Showcase source code. They cannot be used with the precompiled app (i.e., the **precompiled-static-app.zip** download).

You can override the content and appearance of some of your site's elements by using your own HTML templates and CSS.

## Components that Can Be Customized

**header**

The main header of Showcase which contains the banner logo, menu button and search components (if enabled).

**toolbar**

The toolbar contains the back button and video title.

**toolbarVideo**

A custom version of the toolbar but created separately so it can be customized. This toolbar contains the back, share and Save Video buttons.

**footer**

The footer of the site.

**search**

This component renders a search button and opens an input field when the user clicks on the search button.

**videoDetails**

Show the title, description and duration of a item.


## Custom HTML

Any template can be overruled by creating a file in the `app/views` folder using the name directory structure.

For example, if you want to customize the header, create the file `app/views/core/header.html` (or copy the original header from `bower_components/jw-showcase-lib/views/core/header.html`).

When running `grunt serve` or `grunt build` these custom templates will be used.

## Custom Header SCSS

Create the file `app/styles/components/_jwHeader.scss` and add the following content:

```
.jw-header {
  
  // add your custom scss here
  
}
```

The header can also be changed using SCSS variables in `app/styles/main.scss`.

```

// change header height to 100px
$header-height: 100px;

// change header background color to #ff0000
$header-bg-color: #ff0000;

//
// Import Base
// --------------------------------
@import '../../bower_components/jw-showcase-lib/scss/main';

//
// Import Ionic
// --------------------------------
@import '../../bower_components/ionic/scss/ionic';

```

Below a list of all SCSS variables that can be overruled

```
//
// Colors
// --------------------------------

$main-color: #2b3b57 !default;
$text-color: #363636 !default;
$light-color: #eee !default;
$dark-color: #363636 !default;
$inverse-color: #444 !default;
$disabled-color: #d7dce5 !default;

$primary-color: #f42957 !default;
$success-color: #393 !default;

$header-bg-color: #fff !default;
$header-color: #2b3b57 !default;
$header-hover-color: #f42957 !default;

$toolbar-bg-color: #292929 !default;
$toolbar-color: #fff !default;
$toolbar-hover-color: $primary-color !default;

$search-border-color: #cbced5 !default;
$search-height: 70px !default;


$black: #000;
$white: #fff;
$gray: #999;

$facebook: #3b5998;
$twitter: #55acee;

//
// Base
// --------------------------------

$text-color-base: #363636 !default;
$font-family-base: Helvetica Neue, Helvetica, Arial, sans-serif !default;
$font-size-base: 16px !default;

$jwy-icon-path: '../fonts' !default;

$container-width-mobile: 100%;
$container-width-tablet: 685px;
$container-width-desktop: 800px;

//
// Responsive
// --------------------------------

$mobile-max-width: 767px !default;
$tablet-max-width: 991px !default;

$tablet-min-width: $mobile-max-width + 1 !default;
$desktop-min-width: $tablet-max-width + 1 !default;

//
// Themes
// --------------------------------

$theme-light-bg-color: #d7dbe6 !default;
$theme-dark-bg-color: #363636 !default;

$theme-light-slider-slide-loading-bg-color: #979797 !default;
$theme-dark-slider-slide-loading-bg-color: #1a1a1a !default;

$theme-light-slider-title-error-color: #979797 !default;
$theme-dark-slider-title-error-color: #979797 !default;

//
// Header
// --------------------------------

$header-height: 90px !default;
$header-nav-width: 120px !default;
$header-bg-color: #fff !default;
$header-padding: 10px;

$header-height-mobile: 60px !default;
$header-nav-width-mobile: 50px !default;

//
// Toolbar
// --------------------------------

$toolbar-height: 50px !default;
$toolbar-padding: 10px !default;
$toolbar-bg-color: #292929 !default;
$toolbar-nav-width: 80px !default;

//
// Card
// --------------------------------

$card-text-color: #4a4a4a !default;

//
// Dialog
// --------------------------------

$dialog-text-color: #4a4a4a !default;

//
// Card toasts
// --------------------------------

$card-toast-removed-bg-color: $primary-color !default;
$card-toast-added-bg-color: $success-color !default;

//
// Card slider
// --------------------------------

$featured-slider-bg-color: #111 !default;
```