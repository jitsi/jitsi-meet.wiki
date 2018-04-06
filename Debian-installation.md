## Add stable package repository

To use our Debian / Ubuntu repository add this line to the list of repositories 

`"deb https://download.jitsi.org stable/"`

 in /etc/apt/sources.list

Then add the gpg key to your keyring: 
`wget -qO - https://download.jitsi.org/jitsi-key.gpg.key | sudo apt-key add -`

## Add nightly package repository

To use our debian/ubuntu nightly repository add this line to the list of repositories "deb https://download.jitsi.org unstable/" to /etc/apt/sources.list

Then add the gpg key to your keyring: 
`wget -qO - https://download.jitsi.org/jitsi-key.gpg.key | sudo apt-key add -`

## Install

And update your package lists:
`apt update`

Install with:
`apt install jitsi-meet`