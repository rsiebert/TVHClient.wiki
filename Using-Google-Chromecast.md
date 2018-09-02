# Setup Streaming
1. Create an audio codec profile for vorbis: [cast-vorbis](https://imgur.com/YXYZLBg)
2. Create a video codec for VP8: [cast-libvpx](https://imgur.com/6dxkj2S)
   * When using an Intel GPU it is possible to use VA-API hardware acceleration: [cast-vp8-vaapi](https://i.imgur.com/vOndNHV.png)
3. Create a stream profile: [cast](https://imgur.com/FDpkoa4)

# Setup anonymous access

1. Go to Users, Access Entries and add an anonymous user:
   * Username: * ([example](https://imgur.com/mMtC84T))
   * Streaming: `Basic, Advanced, HTSP`
   * Streaming profiles: _all_ or _preferred_
2. Set anonymous access on the profile ([example](https://imgur.com/NoLif1h))

# Setup TVHClient

1. Make sure to use an IP-address (e.g. 192.168.1.100) instead of DNS-name for the connection
2. Set the following settings:
   * Under Casting set Cast playback profile to `cast`
   * Under Video and audio parameters set Media container to `WebM`
