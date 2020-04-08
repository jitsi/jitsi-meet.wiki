Being WebRTC compatible, and running in a browser-like environment, the encryption is provided by this environment.

All communication between the clients and the server are encrypted, signalling (messages and so on) go over https, the media is encrypted by WebRTC.

WebRTC mandates SRTP-DTLS to be used, so that's what's used in Jitsi Meet. You can find some [more detail about the ciphers and hashes here](https://www.callstats.io/blog/2018/05/16/a-explaining-the-secure-real-time-transport-protocol-srtp).  

Galois/Counter Mode (GCM) is not enabled by default yet, take a look at [this Chromium issue report](https://bugs.chromium.org/p/chromium/issues/detail?id=713701).

Now, with all of the above, in P2P calls end-to-end encryption is achieved. **Jitsi Meet uses a P2P mode when there are just 2 participants in a call.**

So what happens when there are more than 2 participants? Then the media gets routed through a server, our very own Jitsi Videobridge. Then encryption is done hop-by-hop. That is, media is decrypted by the bridge and encrypted again when sending it out. This is necessary to do advanced video routing because some of the video frame information (such as if a frame is a keyframe, temporal layer index, etc) is only available inside the payload.

There are ongoing efforts to provide a per-frame encryption hook so applications can encrypt media end-to-end, but those are not available yet as of December 2019.

## References

* https://community.jitsi.org/t/specifications-of-jitsi-encryption/20989/3