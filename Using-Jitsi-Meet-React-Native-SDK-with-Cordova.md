# Installation
Install by running the following in your cordova project:
```
cordova plugin add https://github.com/findmate/cordova-plugin-jitsi-meet
```

# Usage
```
const roomId = 'your-custom-room-id';

jitsiplugin.loadURL('https://meet.jit.si/' + roomId, roomId, false, function (data) {
    if (data === "CONFERENCE_WILL_LEAVE") {
        jitsiplugin.destroy(function (data) {
            // call finished
        }, function (err) {
            console.log(err);
        });
    }
}, function (err) {
    console.log(err);
});
```

# Is this plugin production ready?
Yes, this plugin is used in a production app and has been successfully submitted and approved to both Apple and Play stores (in Feb 2020). This fork was created specifically to solve the outstanding issues of other plugins to be able to get that app into the stores.

# Caveats
On iOS, you must manually include the WebRTC/Jitsi framework binaries. Instructions on this can be found at: https://github.com/findmate/cordova-plugin-jitsi-meet/