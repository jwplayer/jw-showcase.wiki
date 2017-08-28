# JW Showcase Javascript API

## Initialisation

Before you can interact with the jwShowcase API you should wait until Showcase is ready. To do so, register a `ready` event listener:

```javascript=
jwShowcase.on('ready', function () {
  var settings = jwShowcase.settings.get();
  var feeds    = jwShowcase.feeds();
});
``` 

## Event listener

**jwShowcase.on(event, callback)**

Add a custom event listener.

```javascript=
jwShowcase.on('ready', function () {
  // showcase is loaded
});
```

**jwShowcase.off**

Remove registered event listener.

```javascript=
jwShowcase.off('ready', readyHandler);
```

## Configuration

**jwShowcase.config()**

Returns the configuration object.

```javascript=
var config = jwShowcase.config();

if (config.options.enableContinueWatching) {
  clearContinueWatchingBtn.style.display = 'block';
}
```

## Feeds

**jwShowcase.feeds()**

Returns a array with all feeds loaded in Showcase. These include the continue watching and saved videos feeds.

```javascript=
var feeds = jwShowcase.feeds();

feeds.forEach(function (feed) {
  console.log(feed);
});
```

## User settings

**jwShowcase.settings.get( [parameter] )**

When the parameter is given, return the value of the given parameter. When not giving a parameter it returns all settings. Possible options are: continueWatching, conserveBandwidth, and cookies.

```javascript=
var continueWatchingValue = jwShowcase.settings.get('continueWatching');
var allSettings = jwShowcase.settings.get();
```

**jwShowcase.settings.set( parameter, value )**

Set given value for the given parameter. Possible options are: continueWatching, conserveBandwidth, and cookies.

```javascript=
jwShowcase.settings.set('continueWatching', true);
```

**jwShowcase.on( 'settingsChanged', callback )**

Listen to changes in the settings. This is also called in the initial phase after the settings are retrieved from the localStorage.

```javascript=
jwShowcase.on('settingsChanged', function (settings) {
  // example: update checkbox element with the new setting value
  conserveBandwidthCheckbox.checked = settings.conserveBandwidth;
});
```

## Navigation

**jwShowcase.state.go( stateName, [parameters] )**

Navigate to the given state and parameters. All states are listed below:

```javascript=
// dashboard has no parameters
jwShowcase.state.go('root.dashboard');

// navigate to the feed page
jwShowcase.state.go('root.feed', {
  feedId: '123456' // required
});

// navigate to the video page
jwShowcase.state.go('root.video', {
  feedId: '123456',  // required, can be obtained from `item.feedid` or `feed.feedid`
  mediaId: '123456', // required, can be obtained from `item.mediaid`
  slug:    'title',  // required, can be obtained from `item.$slug`
  startTime: 10,     // optional, start the video at the given time in seconds
  autoStart: true    // optional, when true start the video playback on load 
});

// navigate to the search page
jwShowcase.state.go('root.search', {
  query: 'search+string',  // required, search string
});
```

**jwShowcase.state.goBack()**

Navigate to the previous state

```javascript=
jwShowcase.state.goBack();
```

**jwShowcase.state.get()**

Get the current state object.

```javascript=
var state = jwShowcase.state.get();
var params = state.params;

if (state.name === 'root.dashboard') {
  // I'm on the dashboard page!
}
```

**jwShowcase.on( 'stateChanged', callback )**

Listen to changes in the state. This is also called in the initial phase when the first state has been loaded.

```javascript=
jwShowcase.on('stateChanged', function (state) {
  console.log(state);
});
```

## Sidebar

**jwShowcase.sidebar.toggle()**

Toggle the sidebar.

```javascript=
jwShowcase.sidebar.toggle();
```

**jwShowcase.sidebar.show()**

Show the sidebar.

```javascript=
jwShowcase.sidebar.show();
```

**jwShowcase.sidebar.hide()**

Hide the sidebar.

```javascript=
jwShowcase.sidebar.hide();
```

## Saved videos

**jwShowcase.watchlist.hasItem( item )**

Returns true if the given item is in the watchlist feed.

```javascript=
if (jwShowcase.watchlist.hasItem(item)) {
  // item is in the watchlist feed
}
```

**jwShowcase.watchlist.addItem( item )**

Add the given item to the watchlist feed.

```javascript=
jwShowcase.watchlist.addItem(item);
```

**jwShowcase.watchlist.removeItem( item )**

Removes the given item from the watchlist feed.

```javascript=
jwShowcase.watchlist.removeItem(item);
```

**jwShowcase.watchlist.clearAll()**

Removes all items from the watchlist feed.

```javascript=
jwShowcase.watchlist.clearAll();
```

## Continue watching

**jwShowcase.watchProgress.hasItem( item )**

Returns true if the given item is in the watch progress feed.

```javascript=
if (jwShowcase.watchProgress.hasItem(item)) {
  // item is in the watchProgress feed
}
```

**jwShowcase.watchProgress.addItem( item, progress )**

Add the given item to the watchProgress feed with a progress between 0 and 1.

> **note** the watchProgress feed automatically removes items with a progress lower than 0.1 or higher than 0.9.

```javascript=
jwShowcase.watchProgress.addItem(item, 0.5);
```

**jwShowcase.watchProgress.removeItem( item )**

Removes the given item from the watchProgress feed.

```javascript=
jwShowcase.watchlist.removeItem(item);
```

**jwShowcase.watchProgress.clearAll()**

Removes all items from the watchProgress feed.

```javascript=
jwShowcase.watchlist.clearAll();
```
