
## Apache James SMTP/POP (MacOS, Unix, Windows)
 
The Demo Machine includes ways to setup a local SMTP/POP/IMAP server, Apache James v3. This allows for demos requiring the use of email (inbound and outbound) with local server and demo users. 

The email server is setup with inboxes for the users defined in the demo.emailserver.users.* properties and the domains defined in the demo.emailserver.domains.* properties.

Your can configure your preferred email client (e.g. Mac Mail) for these inboxes as per the demo.emailserver.* properties, e.g.:
- SMTP server is on port 1025 (no SSL), driven by demo.emailserver.smtp property
- POP server is on port 1110 (no SSL), driven by demo.emailserver.pop property
- password is "password", driven by demo.emailserver.password property
- user name is the email address

The email server can be started/stopped from the Demo Machine GUI (Infrastructure menu) and via the ANT start_james and stop_james targets. The james_config target lists the registered users and domains.

## FFMPEG (MacOS)

The demo machine includes ways for to setup a local FMPEG install on MacOS. This allows for video thumbnails and renditions to be generated, this is used by AEM Assets and AEM Communities.

Once installed, don't forget to add the /ffmpeg folder to your local PATH variable (e.g. in ~/.bash_profile on MacOS or in the system environment variables on Windows)

On Windows/Unix, you have to install FFMPEG separately.

FFMPEG can be downloaded/installed from the Demo Machine GUI (Infrastructure menu) and via the ANT download_ffmpeg and install_ffmpeg targets.

### FFMPEG on OSX

On MacOS, you can also do:
brew install ffmpeg (assuming you have installed brew) 

### FFMPEG on Unix/CentOS

On Unix, you can also 
rpm --import
http://packages.atrpms.net/RPM-GPG-KEY.atrpms
modify /etc/yum.repos.d/atrpms.repo as per
http://tecadmin.net/install-ffmpeg-on-linux/
yum install ffmpeg

### FFMPEG on Unix/RHEL
sudo su
cd /usr/local/bin
wget http://ffmpeg.gusari.org/static/64bit/ffmpeg.static.64bit.latest.tar.gz
tar -xzf ffmpeg.static.64bit.latest.tar.gz
rm ffmpeg.static.64bit.latest.tar.gz