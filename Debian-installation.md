## Unstable

Source: https://jitsi.org/Main/DebianRepository

To use our Debian / Ubuntu repository add this line to the list of repositories "deb http://download.jitsi.org/deb unstable/" in /etc/apt/sources.list

You can also download the .deb package and install it with dpkg -i package.deb. It will automatically add our repository to your system so that it will keep Jitsi up to date. Next time you upgrade your system, Jitsi will be automatically updated to its latest version. If you manually add Jitsi to your sources list you will cause GPG Error Warnings! 

You can resolve the warnings with: 
`wget -qO - https://download.jitsi.org/nightly/deb/unstable/archive.key | apt-key add -`


## Nightly

nightly: https://jitsi.org/Main/DebianNightlyRepository

To use our debian/ubuntu nightly repository add this line to the list of repositories "deb http://download.jitsi.org/nightly/deb unstable/" to /etc/apt/sources.list

Then add the gpg key to your keyring: 
`wget -qO - https://download.jitsi.org/nightly/deb/unstable/archive.key | apt-key add -`

And update your package lists:
`apt-get update`

Install with:
`apt-get install jitsi-meet`