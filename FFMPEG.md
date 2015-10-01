The demo machine includes ways for downloading and installing FFMPEG on MacOS (ant download_ffmpeg then ant install_ffmpeg), but there are other ways:
## OSX
brew install ffmpeg (assuming you have installed brew) 

## CentOS
rpm --import
http://packages.atrpms.net/RPM-GPG-KEY.atrpms
modify /etc/yum.repos.d/atrpms.repo as per
http://tecadmin.net/install-ffmpeg-on-linux/
yum install ffmpeg

## RHEL
sudo su
cd /usr/local/bin
wget http://ffmpeg.gusari.org/static/64bit/ffmpeg.static.64bit.latest.tar.gz
tar -xzf ffmpeg.static.64bit.latest.tar.gz
rm ffmpeg.static.64bit.latest.tar.gz