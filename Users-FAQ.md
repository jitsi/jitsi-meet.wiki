Frequently asked questions for Jitsi Meet server, desktop and mobile clients.

When consulting a forum post, consider "Watching" it so you're notified of the latest discussions.

# General 

* **How can I reserve a room in advance ?**<BR>
You can't reserve rooms. This is by design, anyone can use any name to start a meeting. Rooms are not persistent, when you close your browser or application _the room and all its data will disappear_.<BR>On public servers like https://meet.jit.si it is advised to use a long name or unique name and set a password. 

* **I really need full remote desktop control of participants, where is it ?**<BR>
Remote desktop control is only possible on systems running the Jitsi Meet desktop application. This works on Windows, macOS and GNU/Linux systems (see below).

* **How can I setup and schedule a meeting and invitations in advance ?**<BR>
To plan for future meetings, simply choose a meeting URL (`https://serveraddress.com/meetingRoomName`) and send it as a calendar event invitation. Replace `serveraddress.com` and `meetingRoomName` accordingly. [This Chrome extension](https://chrome.google.com/webstore/detail/jitsi-meetings/kglhbbefdnlheedjiejgomgmfplipfeb?hl=en) makes it easier to send such invitations. <BR>You don't even have to open the meeting room in advance. Most servers are configured so the first participant is the moderator so make sure you arrive first.<BR>
On a self-hosted server you could setup user authentication (see the **Server** section below) which will require the first participant in a meeting to identify themselves, thus preventing anyone without an access from creating a new room and "steal" its name.

* **I had setup a meeting with a password a few days/moments ago, now there is no password!**<BR>This is by design. Meeting rooms are not persistent, their data is gone when exiting your browser or application, including any password you may have set.

* **How can I start a breakout room ?** - This isn't implemented in Jitsi Meet.<BR>
  * Feature Request: Breakout Rooms [#5550](https://github.com/jitsi/jitsi-meet/issues/5550)
  * [Possible workaround](https://github.com/jitsi/jitsi-meet/issues/5550#issuecomment-623142652)
* **How can I stream to another service than YouTube ?**<BR>This isn't implemented in Jitsi Meet.
  * For a workaround to stream to RTMP, see [this forum post](https://community.jitsi.org/t/how-do-i-change-youtube-live-stream-to-another-rtmp-server-url/24817/5)
  * Also see these feature requests : 
    * Allow streaming to general RTMP endpoint [#2829](https://github.com/jitsi/jitsi-meet/issues/6156) 
    * Allow Streaming to WebRTC general endpoint [#6156](https://github.com/jitsi/jitsi-meet/issues/6156) 

# Mobile
# Desktop
* **Where is the Jitsi Meet desktop application ?**<br>
There is a cross-platform Jitsi Meet application developed using [Electron](https://www.electronjs.org/) here :<br>
https://github.com/jitsi/jitsi-meet-electron
* **Why should I use (or not) the desktop application ?**
There are two major features which are not available on a Jitsi Meet meeting when using a browser:
  * Full remote control - any user running the desktop application will have an extra "Request desktop control" item in their video thumbnail menu (top right three dots)
  * Always-On-Top window - an option for the application to remain on top of other desktop applications


# Server
* How can I setup user authentication to require user and password for room creation ?<BR>
See [the Jicofo documentation, `Secure Domain` section](https://github.com/jitsi/jicofo#secure-domain) 
