Shim would probably be perfectly happy in other environments, but it is developed around Apache/mod_perl.

Here are some installation notes. This is definitely a work in progress, and will be continually edited and appended to.

### CentOS/Fedora/SciLi/RHEL

This is what I'm most familiar with, and, at this point, what I can confidently write some documentation for.

You'll need sudo privileges a server running one of the above distros, with a current version of **httpd** (Apache 2.4) installed and enabled.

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

This documentation assumes that your site's document root and Shim's document root are the same, i.e. your site's index page is your blog. If you want Shim to be in a subdirectory like http://example.com/blog, the appropriate changes should be made to your Apache config file.

We'll use a separate config file with a VirtualHost directive. If you're hosting a single site and want to configure everything in httpd.conf, just remove the VirtualHost lines from the following.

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

</VirtualHost>




