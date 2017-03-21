Shim would probably be perfectly happy in other environments, but it is developed around Apache/mod_perl.

Here are some installation notes. This is definitely a work in progress, and will be continually edited and appended to.

### CentOS/Fedora/SciLi/RHEL

This is what I use, and, at this point, what I can confidently write some documentation for.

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

### Server Configuration


