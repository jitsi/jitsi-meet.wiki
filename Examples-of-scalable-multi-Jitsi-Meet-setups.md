This file links to repositories exampling how to set up a scalable network of Jitsi Meet/JVB/Jibri instances. Please add your noteworthy, big scaled project's repository only if it's helpful or could be a template for other development.


## Switch.ch: Ansible Playbooks for OpenStack
This is NOT Plug and Play - but it should be easy enough to extract a working configuration.
* Built for: https://switch.ch/meet
* Repositories: https://github.com/switch-ch/jitsi-deploy
  
Features:  
* Multiple Front-end Jitsi-Meet instances (in our case, one per university)
* Pool of shared video-bridges (all front end instances share the same pool of videobridges) using the new MUC feature
* Nginx / Latest nightly version of Nginx
* Shibboleth Authorisation (but this currently only works with older (August 2019) version of Jitsi/Jicofo)  


## Terraform + Ansible Setup for AWS
Based on the Switch.ch playbook
* Built for: Guardian Project Ops

Repositories:  
* the full terraform+ansible package guardianproject-ops/jitsi-aws-deployment
* just the ansible role for jitsi guardianproject-ops/ansible-jitsi
* for those interested in just the nginx geoip: https://gitlab.com/snippets/1964410#nginx-geoip 

Features:
* No requirement of running multiple jitsi-meet instances like with Switch.ch, though one certainly could.
* Allows for JVBs running in different AWS regions, and using octo to route participants to the closest videobridge.
* Privacy-focused - logs are kept to a minimum, no ips logged, etc.



***

Sources:
https://community.jitsi.org/t/working-multi-jitsi-meet-multi-videobridge-setup/24704.