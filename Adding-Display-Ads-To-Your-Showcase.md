This page will help you get started with DFP display ads on your Showcase. We will not cover how to setup DFP, although we do recommended to make your ad paths responsive.

# Positions / Slots

Showcase has 3 predefined ad positions which you can use to insert DFP ads. It's currently not possible to change or move these positions, but we have intentions to add more in the future.

### Above the video

- Slot identifier: "above-video"
- Shown on: tablet
- Ad sizes: leaderboard (728x90) and medium rectangle (300x250)

### Below the video

- Slot identifier: "below-video"
- Shown on: desktop, tablet, and mobile
- Ad sizes: leaderboard (728x90) and medium rectangle (300x250)

### Rail

- Slot identifier: "rail"
- Shown on: desktop
- Ad sizes: medium rectangle (300x250)

# Configuration

We've made the display ads configuration really simple. You only have to match your DFP paths to the correct identifier. Make sure that your DFP paths are able to serve the ad sizes being used in the selected position.

The `displayAds` contains two fields: 

- `client` is used to configure the ad client. Currently, we only have support for `dfp`.
- `slots` is the mapping between ad positions in Showcase and your DFP paths.

```
{
  "version": "2",
  ...
  "options": {
    "displayAds": {
      "client": "dfp",
      "slots": {
        "above-video": "/123456789/ad-path1",
        "below-video": "/123456789/ad-path2",
        "rail-video": "/123456789/ad-path3"
      }
    }
  }
}
```

# Debugging

If your display ads don't display you can try to:

- visit your DFP dashboard for debugging stats.
- type `googletag.openConsole()` in your browser developer tools to open the Google DFP debugging console.
