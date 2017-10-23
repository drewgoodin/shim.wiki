### CentOS/RHEL or similar

You'll need sudo privileges and a current version of **httpd** (Apache 2.4) installed and enabled.

If **mod_perl** isn't already installed and enabled on your server, there's a quick and easy package for that.

Install this repository first:

`sudo yum install -y epel-release`

This configures the necessary yum repos for you.

Then, mod_perl:

`sudo yum install -y mod_perl`

### Perl Modules

A good CPAN client comes in handy here. I love **cpanminus**, which you can install via the **cpan** utility or as a binary. The command line utitlity is **cpanm**.

For the binary:

`sudo yum install -y perl-App-cpanminus`

Shim only depends on three modules (which in turn have their own dependencies, but cpanm will resolve them):

- HTML::Mason
- Text::Markdown
- DateTime

Module installation is as simple as:

`sudo cpanm HTML::Mason`

etc.

### Shim Installation and Server Configuration

Installation of the source can be done simply by cloning the master Shim branch into whichever directory you're using to host web files.

`git clone --single-branch http://github.com/goodind1/Shim`

This example assumes that your site's document root and Shim's document root (i.e. MasonCompRoot; see below) are the same. If you want Shim to be in a subdirectory like http://example.com/blog, the appropriate changes should be made to your Apache config file.

This example use a separate config file with a VirtualHost directive, to be placed in the /httpd.conf.d directory. Make sure your main Apache config file contains the following line, and that your Shim config file is of the form "*.conf":

`Include conf.modules.d/*.conf`

If you're hosting a single site and just want to configure everything in /etc/httpd/conf/httpd.conf, simply remove the VirtualHost lines from the following.

Here is the config file from my own site.

**/etc/httpd/conf.d/usewarnings.conf**  
```
<VirtualHost *:80>

ServerName usewarnings.com  
ServerAdmin drew@usewarnings.com  
PerlModule HTML::Mason::ApacheHandler  
PerlSetVar  MasonCompRoot    /home/k/www/html/usewarnings/shim  
PerlSetVar  MasonDataDir     /etc/httpd/mason/shim  
DocumentRoot "/home/k/www/html/usewarnings/shim"  
ErrorDocument 500 /error.html  

SetHandler perl-script  
PerlHandler HTML::Mason::ApacheHandler  

<Directory /home/k/www/html/usewarnings/shim>  
AllowOverride None  
Require all granted  
</Directory>  

<Directory /home/k/www/html/usewarnings/shim/Shim>  
AllowOverride None  
Require all denied  
</Directory>  

<Directory /home/k/www/html/usewarnings/shim/logged-in>  
AuthType Basic  
AuthName Owner   
AuthUserFile /usr/local/etc/shim/.userdb  
Require valid-user   
</Directory>  

</VirtualHost>
```

You'll also need to create the Mason data directory. Per the Apache config, it'll be at /etc/httpd/mason. Make apache the owning group and make sure it can write to it:

'sudo chown root:apache /etc/httpd/mason'
'sudo chmod g+w /etc/httpd/mason'

Before restarting httpd, we'll need to create the username/password file that the AuthUserFile directive refers to:
```
mkdir /usr/local/etc/shim  
touch /usr/local/etc/shim/.userdb  
htpasswd /usr/local/etc/shim/.userdb [desired username]  
```

The htpasswd line above creates an authorized user for creating and managing content on the site. You can make as many of these as you like, but Shim was really intended for a single user.

***important: make sure Apache's MimeMagic feature is not in use, as least for your Shim virtual host. This module guesses how web files should be handled based on their contents. We want everything to be handled as a Mason script.***

### File Permissions 

Whichever group httpd runs as on your server (by default, 'apache') will need some write permissions to create, edit, and delete posts. Change into the Shim directory, and then:

`sudo chown [site admin's username]:[httpd group name] nowrap/posts/`  
`sudo chown [site admin's username]:[httpd group name] nowrap/posts/*`  
`sudo chown [site admin's username]:[httpd group name] nowrap/tags`

The above assumes 664 permissions on all files and 775 permissions on all directories (under Shim). Don't worry about making files executable; the PerlHandler directive ensures Mason runs everything as a script.

Restart Apache:

`sudo systemctl restart httpd`

You'll need to authenticate to create and edit content. To do this, just go to the "/logged-in" version of the site. For example, if Shim is installed on http://myblog.com, you can log in by visiting http://myblog.com/logged-in.




