Create an user called ```notifu``` and select that user:
```
sudo useradd -b /opt --create-home --system --shell /bin/bash notifu
sudo su - notifu
```
Install RVM and ruby
```
\curl -sSL https://get.rvm.io | bash
source /opt/notifu/.rvm/scripts/rvm
rvm install 2.1.1
```
Clone this repository into directory ```app```:
```
git clone http://github.com/blufor/notifu.git app
```
Chdir into the ```app``` directory and trust app's ```.rvmrc``` (by pressing **y**):
```
cd app/
```
Now disable the warning:
```
rvm rvmrc warning ignore /opt/notifu/app/.rvmrc
```
Install required gems:
```
gem install bundler
bundle install
rvm alias create notifu 2.1.1@notifu
rvm wrapper 2.1.1@notifu
```
Exit notifu's ENV and symlink scripts:
```
exit
sudo ln -nfs /opt/notifu/app/notifu /usr/local/bin/notifu
sudo ln -nfs /opt/notifu/app/config /etc/notifu
sudo ln -nfs /opt/notifu/app/lib/sensu/handler.rb /etc/sensu/extensions/handlers/notifu.rb
```

That's it for installation!