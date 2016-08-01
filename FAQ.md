This page contains answers to frequently asked questions about JW Showcase.

### Q: Why am I getting 404 "Page not found" errors on my site?

A: Your site is not (or improperly) configured for URL rewriting, which is required for Showcase. In most cases, the errors are because you did not copy the `.htaccess` file from the Showcase release package to your site. For more info, see the "[[Deploying JW Showcase]]" page in this Wiki.

### Q: Why am I getting the error "{{ rootVm.dataStore.error.message }}" when I try to load my site?

A: By default, JW Showcase assumes the site is in your top-level web document root (/). If you want to use a subdirectory (for example, /video/), edit the index.html file and replace the slash in `<base href="/">` with your subdirectory (for example, "/video/").