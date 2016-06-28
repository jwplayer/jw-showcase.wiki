Building from source is not required to create a JW Showcase site and should only be done by advanced users. Most users should download the latest [precompiled release](https://github.com/jwplayer/jw-showcase/releases).

## Install Required Tools

Make sure you have [Node, NPM](https://nodejs.org) and [Compass](http://compass-style.org/) installed on your machine, then install Grunt and Bower globally using NPM.

```
$ npm i grunt-cli -g
$ npm i bower -g
```

Install NPM and Bower dependencies:

```
$ cd /path/to/source/
$ npm install
```

Install [Compass](http://compass-style.org/) (requires Ruby):

```
$ gem install compass
```

## Testing Locally

You can test your site in a local environment using Grunt. To start the Grunt livereload server on your local machine run `grunt serve`.

If you want to build the ready-to-release application run `grunt build`.

Use the `--url` option to define the URL of your location where the JW Showcase application will run. This will populate the `<base href="">` tag and `<meta property="og:image">` tags with your url.

```
$ grunt build --url=http://yourdomain.com/path/to/JWShowcase/
```

To deploy your site, copy the contents of the `dist/` folder to your web root and then follow the instructions in [Getting Started](https://github.com/jwplayer/JW Showcase/wiki/Getting-Started).

## Automated Testing

To run Protractor tests locally make sure you have an running selenium standalone server on port 4444. Then execute
the following command to start testing.

```
$ grunt test:protractor:local
```

To test in BrowserStack add the credentials to your environment variables.

```
$ export BROWSERSTACK_USER=username
$ export BROWSERSTACK_KEY=authkey
```

Then run the following Grunt task.

```
$ grunt test:protractor:browserstack
```
