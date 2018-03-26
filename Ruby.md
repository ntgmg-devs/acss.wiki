This page contains resource links and best practices for Ruby development. As always, if you have a question feel free to shoot me an email at xan@noisetouchesgenerations.com with the subject **Ruby**
***
## Ruby Development Environment Setup 
### 1.1 Completely uninstall Ruby (_Optional_)
(Note: Before uninstalling Ruby ensure that you have a working version of [HomeBrew](https://brew.sh/) / [LinuxBrew](http://linuxbrew.sh/)  :beer: ).
It is recommended to start with a clean install of Ruby.
On Ubuntu you can run the following command sequence `apt-get purge ruby; apt-get autoremove`. (Note: be aware that `apt-get purge` will not remove any configuration files located in your home directory - be sure to remove these manually if applicable)

### 1.2 Install Ruby using rbenv and ruby-build
- Install the latest vesion of rbenv and ruby-build using the instructions [here](https://github.com/rbenv/rbenv).  It is recommended to take time to read some of the rbenv documentation.
- Install Ruby 2.3.4 using the following command `rbenv install 2.3.4`

### 1.3 Install Bundler
- We use Bundler to manage our dependencies. download Bundler using the following command `gem install bundler`

 
