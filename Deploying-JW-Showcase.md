# Deploying JW Showcase

JW Showcase can be easily deployed by uploading the application to the public web folder of your server. However, since JW Showcase uses pretty URL's (html5Mode) some minor server configuration is required.

## Apache

JW Showcase includes a `.htaccess` file with configuration rules that should work by default in your Apache environment. If it does not work in yours, use the following snippet in the vhost configuration of your site:

```
<VirtualHost *:80>
  ServerName yourdomain
  DocumentRoot /var/www
  <Directory /var/www>
    <ifModule mod_rewrite.c>
        RewriteEngine On
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteCond %{REQUEST_FILENAME} !-d
        RewriteRule (.*) index.html [L]
    </ifModule>
  </Directory>
</VirtualHost>
```

By default, JW Showcase assumes the site is in your top-level web document root. If you want to use a subdirectory (for example, http://yourdomain.com/video/), change the paths in the example above to your paths. For example, to use `http://yourdomain.com/video/``, replace /var/www` with `/var/www/video`.

Read more about RewriteRules in virtual hosts in the [Apache documentation](https://httpd.apache.org/docs/2.4/rewrite/vhosts.html)

## Nginx

Update your Nginx configuration location block to include the try_files directive:

```
location / {
	# ...
	try_files $uri$args $uri$args/ $uri/ /index.html =404;
}
```

By default, JW Showcase assumes the site is in your top-level web document root. If you want to use a subdirectory (for example, http://yourdomain.com/video/), change the paths in the example above to your path. For example, to use `http://yourdomain.com/video/`, replace `location /` with `location /video`.

Read more about the try_files directive in the
[Nginx docs](http://nginx.org/en/docs/http/ngx_http_core_module.html#try_files)

## Amazon S3

In the [Amazon S3 Console](https://console.aws.amazon.com/s3/home), add the following snippet to the bucket `redirection rules` in the bucket's Properties panel and change yourdomain.com to your actual domain. For more information about editing bucket properties, see the [Amazon S3 documentation](http://docs.aws.amazon.com/AmazonS3/latest/dev/HowDoIWebsiteConfiguration.html).

```
<RoutingRules>
  <RoutingRule>
    <Condition>
      <HttpErrorCodeReturnedEquals>404</HttpErrorCodeReturnedEquals>
    </Condition>
    <Redirect>
      <HostName>yourdomain.com</HostName>
      <ReplaceKeyPrefixWith>#/</ReplaceKeyPrefixWith>
    </Redirect>
  </RoutingRule>
</RoutingRules>
```

By default, JW Showcase assumes the site is in your top-level web document root. If you want to use a subdirectory (for example, http://yourdomain.com/video/), use this rule:

```
<RoutingRules>
    <RoutingRule>
        <Condition>
            <KeyPrefixEquals>video</KeyPrefixEquals>
            <HttpErrorCodeReturnedEquals>403</HttpErrorCodeReturnedEquals>
        </Condition>
        <Redirect>
            <HostName>yourdomain.com</HostName>
            <ReplaceKeyPrefixWith>video/#</ReplaceKeyPrefixWith>
        </Redirect>
    </RoutingRule>
</RoutingRules>
```