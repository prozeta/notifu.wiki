## Requirements

- RVM with ruby **>=2.1.1*
- Running Sensu monitoring framework
- Running Syslog on nodes where Notifu will run (optional)
- ElasticSearch cluster (optional)

## Install
Create an user called ```notifu``` and select that user:
```
sudo useradd -h /opt/notifu --system --shell /bin/bash notifu
sudo su - notifu
```
Clone this repository into directory ```app```:
```

git clone http://github.com/blufor/notifu.git app && cp app/
```
Run install script:
```
scripts/install.sh
```
Check if notifu was installed successfully:
```
notifu help
```
