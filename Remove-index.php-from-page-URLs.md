# Clean URLs using Apache:

**1) Check for Apache rewrite module**
You'll need mod rewrite enabled. To see if you have it enabled, create a page info page and check the page output. Make sure you can see the 'mod_rewrite' listed under the apache2handler section

<img width="968" alt="apache2handler" src="https://user-images.githubusercontent.com/223824/99850542-880c9680-2b4b-11eb-9580-a48152184d63.png">

To create a php info page, create a new file e.g. info.php in the root folder of NADA and add the below content and then load the file via web browser to see the output:

```
<?php phpinfo(); ?>
```

If you don't see the `mod_rewrite` installed, you'll need to install it to continue. For linux, you can install by running:

```
$ sudo a2enmod rewrite
```

and then restart apache services

```
$ sudo service apache2 restart
```


**2) .htaccess file**
1) Create or edit the  '.htaccess' file in the root folder of NADA and add the following lines.

```
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule (.*) /index.php/$1 [L]
```

**3) Config file**
Edit the `application/config/config.php` file and look for this line:

```
$config['index_page'] = 'index.php';
```

and change it to:

```
$config['index_page'] = '';
```

Save the file and test the website pages to see everything works.