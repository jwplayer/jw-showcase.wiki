Building from source is not required to create a JW Showcase site and should only be done by advanced users. Most users should download the latest [precompiled release](https://github.com/jwplayer/jw-showcase/releases).

## Important note about Bower linking jw-showcase-lib 

The core Showcase code is contained in a library called `jw-showcase-lib`. This code is imported automatically from Github into your jw-showcase project as a Bower dependency. 

However, if you want to make significant changes to the source code of your Showcase app, we recommended that you clone the `jw-showcase-lib` repository and then `bower link` the repository locally. This will ensure that you can track your `jw-showcase-lib` changes in Git, and that they aren't overwritten if you run `bower update`.

Here are the are the steps (assuming you are working in the `jw-showcase` directory):

```
$ cd ..
$ git clone https://github.com/jwplayer/jw-showcase-lib.git
$ cd jw-showcase-lib
$ bower link
$ cd ../jw-showcase
$ bower link jw-showcase-lib
```

All changes are now made to the linked `jw-showcase-lib` directory and not overwritten if you run `bower update` or `git pull` in your main `jw-showcase` project.

## Install Required Tools

Clone the JW Showcase source code:

`git clone https://github.com/jwplayer/jw-showcase.git`

Make sure you have [Node, NPM](https://nodejs.org) and [Compass](http://compass-style.org/) installed on your machine, then install Grunt and Bower globally using NPM.

```
$ gem install compass
$ npm i grunt-cli -g
$ npm i bower -g
```

Install NPM and Bower dependencies:

```
$ cd /path/to/showcase-source/
$ npm install
```

## Generating your Site

To generate your Showcase site, run `grunt build`, copy the contents of the resulting `dist/` folder to your web root, then follow the instructions in [Getting Started](https://github.com/jwplayer/JW Showcase/wiki/Getting-Started).

## Specifying a Custom Path to Your Showcase

By default, Showcase apps are assumed to be in the root level (`/`) of your site. If you want to specify a different location (for example, `/videos`), you can specify the path using the `--url` option when you run grunt. This will populate the `<base href="">` tag and `<meta property="og:image">` tags in your site with your url.

```
$ grunt build --url=http://yourdomain.com/path/to/JWShowcase/
```

## Testing Locally

You can test your site in a local environment using Grunt. To start the Grunt livereload server on your local machine run `grunt serve`.

### Automated Testing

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
