This page will help you get started with the basic configuration of your JW Showcase site. For a visual walkthrough of these steps, see [this JW Player support article](https://support.jwplayer.com/customer/en/portal/articles/2618634-getting-start-with-jw-showcase-for-web).

The basic steps are simple:

- Create a [JW Player account](https://www.jwplayer.com/pricing/).
- Upload your video files to JW Platform or register external video URLs [using either JW Dashboard](https://support.jwplayer.com/customer/portal/articles/1920164-adding-videos-to-your-jw-player-library) or our [Platform API](https://developer.jwplayer.com/jw-platform/).
- Create a player and content playlists in JW Dashboard.
- Get the JW Showcase release code.
- Extract the files from the release Zip.
- Edit your `config.json` file to customize your site.
- Copy the Showcase files to your web server.

## Step 0: Get Set Up with JW Player

For instructions on creating players and playlists, see the "Getting Started" Support topics at [support.jwplayer.com](https://support.jwplayer.com/customer/portal/articles/search?q=jwGetStarted).

## Step 1: Get the Latest Release

Go to the [releases](https://github.com/jwplayer/jw-showcase/releases) page and download the latest precompiled release file (precompiled-static-app.zip).

## Step 2: Extract the Release Archive
​
Extract the `precompiled-static-app.zip` file with Archiver (OS X), WinRAR (Windows) or command `unzip precompiled-static-app.zip -d jw-showcase` (Linux). The directory which contains `index.html` is the webroot of the JW Showcase application.
​
## Step 3: Configure the Application

By default, JW Showcase assumes the site is in your top-level web document root (`/`). If you want to use a subdirectory (for example, /video/), edit the `index.html` file and replace the slash in &lt;base href="/"&gt; with your subdirectory (for example, "/video/").

In the JW Showcase root directory you will find the main configuration file, `config.json`. This file contains multiple parameters such as the name, description and video playlists of your site.

The JW Showcase application requires you to fill in the following parameters in the `config.json` file:

 - `player`

    Place the key of your custom created player from the JW Player Dashboard here. Note that this value is the eight-character identifier of the player, not your JW Player license key. To get the player key, in the JW Dashboard go to **Players** &gt; **Tools**. In the **Cloud Hosted Player Libraries** section at the top of the page, select the player you want to use from the **Player Title** drop down. Then, in the **Cloud Player Library URL** field, copy the eight-character value that appears just before `.js`. This value is the Player key.

 - `theme`

   Choose from our available themes (`light` or `dark`).

 - `siteName`

   The title of your website.

 - `description`

   A short description of your website. JW Showcase will automatically update the `<meta name='description'>` tag in your site to this value, which can help to improve your site's search engine performance.

 - `playlists`

   Eight-character Playlists IDs from the JW Player dashboard. These IDs populate the video "shelves" in your site. For optimal performance and user experience, we recommend a maximum of 10 playlists. 

For more about the parameters, see **Configuration Parameters** below.

### Configuration Parameters

These are the available configuration parameters for the JW Showcase application's `config.json` file. This file can be found in the webroot of the application.

**backgroundColor** (optional)

Override the theme's background color without needing to change CSS (e.g. #ff0000).

**bannerImage**

Location of an JPG, PNG or GIF image to be used as logo in the header (e.g. /images/logo.png).

**description**

Short description of your website. JW Showcase will automatically update the `<meta name='description'>` tag in your site to this value, which can help to improve your site's search engine performance.

**enableContinueWatching** (v3.0.0 and later)

Controls whether or not users see the "Continue Watching" shelf in the app and top-level menu. To display Continue Watching, set to "true". To hide it, set to "false".

**enableCookieNotice**

Controls whether or not users see a popup notice about cookie the first time they visit the site. It is "false" by default. 

**enableFeaturedText**

Controls whether or not title and description text overlays appear on the poster images in the Featured (top) shelf. It is "true" by default. If your thumbnail images contain a lot of text, we recommend setting this to "false". 

This global setting can be overridden by creating a custom parameter in a playlist's metadata in the JW Dashboard. The parameter must be named "showcase.enabledFeaturedText" and set to either "true" or "false".

**enableHeader**

Controls whether or not the site header (banner image, hamburger menu, search box, etc.) is shown. This option is useful if you are embedding Showcase within another web page that has its own header. Default is "true".

**featuredPlaylist** (optional)

An eight-character playlist ID from your JW Player dashboard. This ID populates the top carousel of your site's home page. For optimal performance and user experience, we recommend a maximum of 10 videos in the playlist that you specify.

**footerText** (optional)

Text that will be placed in the footer of the site.

**player**

Player key of your custom created player in the [JW Player dashboard](https://dashboard.jwplayer.com/#/players).

**playlists**

The eight-character Playlists IDs from the JW Player dashboard. These IDs populate the video "shelves" in your site.

**recommendationsPlaylist** (optional, v3.0.0 and later)

The eight-character Playlist ID of the Recommendations playlist that you want to use to populate the "Related Videos" shelf in your site. Note that Recommendations requires a JW Player Enterprise license. For more information about Recommendations playlists, see [this JW Player Support article](https://support.jwplayer.com/customer/portal/articles/2191721-jw-recommendations).

**searchPlaylist** (optional, v3.0.0 and later)

The eight-character Playlist ID of the Search playlist that you want to use to enable search on your site. Note that Search requires a JW Player Enterprise license. For more information about Search playlists, see [this JW Player Support article](https://support.jwplayer.com/customer/portal/articles/2383600-building-managing-data-driven-feeds). 

**siteName**

Title of your website. JW Showcase will automatically update the `<title>` tag of your site to this value when the site loads.

**theme**

Choose between the two available themes `light` or `dark`.


## Step 4: Copy the Showcase Files to Your Web Server

Make sure you copy all the files and directories, including the `.htaccess` file. Mac OS Finder and Windows File Explorer usually treat `.htaccess` as a system file and thus don't show it by default.