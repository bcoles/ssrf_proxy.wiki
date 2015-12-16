### Ubuntu / Debian

```sh
sudo apt-get install ruby ruby-dev rubygems
gem install ssrf_proxy
```


### Red Hat / Fedora / CentOS

```sh
sudo yum install ruby ruby-devel rubygems
gem install ssrf_proxy
```


### Mac OSX

Mac OSX is not officially supported. Attempt at your own risk.

```sh
brew install rbenv rbenv-gem-rehash ruby-build rubygems
gem install ssrf_proxy
```

### Solaris 11

Solaris is not officially supported. Attempt at your own risk.

```sh
# fix $PATH for gnutils
export PATH="/usr/gnu/bin:$PATH"

# rvm - install rvm
curl -sSL https://get.rvm.io | bash -s stable

# rvm - set rvm executable as executable
chmod +x /usr/local/rvm/bin/rvm

# rvm - add rvm function to Bash profile and reload profile
echo ' [[ -s $HOME/.rvm/scripts/rvm ]] && source $HOME/.rvm/scripts/rvm ' >> ~/.bash_profile
source ~/.bash_profile

# rvm - check rvm requirements
rvm requirements

# rvm - install preferred version of ruby with rvm
# rvm install 1.9.3
# rvm install 2.1.7
rvm install 2.2.3

# set gem executable as executable
# chmod +x /usr/local/rvm/rubies/ruby-1.9.3/bin/gem
# chmod +x /usr/local/rvm/rubies/ruby-2.1.7/bin/gem
chmod +x /usr/local/rvm/rubies/ruby-2.2.3/bin/gem

# install libyaml from OpenCSW
# note: as per https://www.opencsw.org/packages/CSWlibyaml-dev/
pkgadd -d http://get.opencsw.org/now
/opt/csw/bin/pkgutil -U
/opt/csw/bin/pkgutil -y -i libyaml_dev
/usr/sbin/pkgchk -L CSWlibyaml-dev # list files

# add /usr/ccs/bin and /usr/sfw/bin to $PATH
export PATH="$PATH:/usr/ccs/bin:/usr/sfw/bin"

# install SSRF Proxy gem
gem install ssrf_proxy
```

### Windows

Windows is not officially supported. Attempt at your own risk.

```sh
# install Ruby - http://rubyinstaller.org/

# install SSRF Proxy gem
gem.bat install ssrf_proxy
```
