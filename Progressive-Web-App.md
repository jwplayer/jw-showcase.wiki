Make sure you stop by [Google's Progressive Web Apps](https://developers.google.com/web/progressive-web-apps/) page to learn how PWA's work!

## Prerequisites

 - HTTPS enabled site

## Download Showcase

Follow all steps in the [[Building from the Source Code]] page to setup a local environment.

## Config.json

Open `app/config.json`and make the desired changes. Read more about the config.json in the [[Getting Started]]

## Manifest.json

Open `app/manifest.json` and make the following changes:
 
 - Fill in your site's name and short_name
 - Fill in your description
 - Choose a color for background_color
 - Choose a color for theme_color
 - If your Showcase is being served from a subdirectory (like https://domain.com/showcase) you need to change the 
  start_url to the same name as your subdirectory.

## Icons

Replace all icons in the `app/images/` directory with your custom icon. Make sure that the size corresponds with the size in the filename.

## Build

Build Showcase with the following command and wait for it to complete:

```
$ grunt build --pwa
```

## Copy the Showcase Files to Your Web Server

Make sure you copy all the files and directories, including the `.htaccess` file, from the `dist/` folder. Mac OS Finder and Windows File Explorer usually treat `.htaccess` as a system file and thus don't show it by default.