# Supplementary Toast research notes

These notes preserve USB-capture counts and static app-package observations behind [the protocol summary](../PROTOCOL.md). Treat them as evidence from specific tests, not as a vendor specification or a complete description of the protocol. Raw captures, app packages, credentials, and device-identifying names are not included.

## Home Wi-Fi provisioning observations

On firmware `0.2.187`, two isolated official app delete actions aligned with BLE command `0x101A` and successful device acknowledgements. Each request body contained only the two-byte sequence. This confirms the command association, not an independent CLI test.

An intentionally wrong password elicited status 1 on `0x1020` without any `0x1021` request. With the correct password, `0x1020` succeeded both times, but the first follow-up `0x1021` returned 1 and the next returned 0. The follow-up used flags `0x4000` and `0xC001` across two frames. Its fields and the reason for the first failure remain unverified. No credentials or raw captures are included.

## iPhone USB capture results

The feature exercise produced one complete TCP connection to port 8899. The 174,740 upstream bytes and 5,820 downstream bytes parsed into 344 and 304 frames with the same nine-byte header layout as BLE, with no leftover bytes.

- Three file transfers used begin/data/end commands `0x0020`, `0x0021`, and `0x0022`. They were grouped under two `0x1003` requests with counts 1 and 2, matching the single and batch exercise.
- Four `0x101D` requests were acknowledged. The first two follow uploads; the next two are independent playback selections.
- Five `0x100F` settings writes were acknowledged. Their bodies include repeated and changed settings values, but the capture has no per-tap timestamps from the user, so it does not uniquely identify which UI choices are local and which settings fields represent play mode or interval.
- Repeated `0x100B`/ `0x100D` pairs were followed by `0x100A` reads. The returned playlist changed order while its count remained constant in the sorting portion.
- Two `0x1009` requests with counts 1 and 2 were acknowledged, consistent with single and batch deletion. There is no subsequent playlist read in this connection to independently verify deletion results.
- Device renaming was not exercised because the UI did not offer it. Account sign-in, Wi-Fi provisioning, and cloud sync were deferred; this capture cannot establish how cloud polling works.

## Verified on hardware

- The Toast advertises GATT service `CE80`; `CE81` accepts writes and `CE82` sends notifications.
- A Mac client successfully queried battery state using command `0x1028`.
- Command `0x1001` returned the hotspot configuration to the Mac client. Keeping the BLE session open while Android joined allowed an independent TCP connection to `192.168.4.1:8899`. The observed hotspot operated on 2.4 GHz, channel 6. The Mac did not leave its existing network.
- The official Android app reported successful local delivery without setting up cloud delivery.
- The independent Mac uploader, using the Android USB TCP bridge, received successful upload, playlist commit, and current-image readback for both a six-band pattern and a generated PNG. The original playlist entries were preserved. The red, white, and blue PNG was also visually confirmed on the physical Toast panel using the Mac camera.
- The CLI uploaded three generated fixtures in a single batch, reordered them, deleted one, then deleted the other two in one request. Playlist readback verified every step and the original order was restored. Playlist responses can span multiple protocol frames; the eight-item response was reassembled on hardware.
- In the resumed hardware acceptance session, the CLI selected and read back every batch image, verified reordering and single/batch deletion, and restored the original playlist and current image. All six intervals and all four modes received successful `0x100F` replies, followed by an acknowledged restore to 1 hour/manual. This verifies writes and acknowledgements, not settings readback or elapsed slide timing.

To upload a photo, connect a trusted ADB device and run:

```sh
uv run --with bleak --with pillow python insta360-toast-probe.py 'EXACT_ADVERTISED_NAME' --android-serial SERIAL --image photo.png --scan-timeout 180
```

Replace `EXACT_ADVERTISED_NAME` with the BLE name shown by the scanner and `SERIAL` with the value from `adb devices`. Wake the Toast until the blue LED flashes. The Mac stays on its current Wi-Fi; the Android device joins the temporary Toast hotspot.

Omit the Android serial and pass `--battery` for a BLE battery reading. Use
`--list` with the serial for JSON containing the playlist and current media ID.
Pass several paths after `--image` for batch delivery. To run other local
operations, put `--tcp` last among the bridge options, followed by one of:

- `--show ID`
- `--reorder ID ...` (supply every existing ID in the desired order)
- `--delete ID ... --yes` (permanent; one or several IDs)
- `--playback HOURS MODE` (acknowledgement without readback; does not reorder existing entries)

The annotated iPhone capture identifies interval values of 1, 4, 8, 12, 24, and
72 hours, encoded as minutes in command `0x100F`. Mode bytes 4, 5, 6, and 7
correspond to `upload-date`, `manual`, `random`, and `pin`. The app also
explicitly submits and commits a new playlist when applying a sort. Use
`--reorder` for an immediate order change; setting the mode alone does not
replicate that app workflow.

The `--self-test` action adds three generated fixtures, reorders them, and
tests single and batch deletion without targeting existing images. If a step
fails, fixtures may remain and the playlist may require manual restoration.

## BLE framing

Captured frames begin with `FE EF 01`. The next three fields are little-endian 16-bit command, flags, and body length. The body begins with a little-endian 16-bit sequence; observed command replies then carry a one-byte status. Match replies by command and sequence.

After status, the observed hotspot response contains a zero byte, then null-terminated strings in fixed slots of 32, 32, and 16 bytes (SSID, password, and gateway), followed by a little-endian 16-bit port. Do not publish captures containing hotspot credentials.

## Upload framing

Three captured files decompressed with zlib to 172,800 bytes each, consistent with 720 × 480 packed four-bit pixels. Each data chunk carries a little-endian 32-bit chunk index, 16-bit byte count, and 16-bit CRC-16/IBM-SDLC, followed by up to 4,079 bytes. The file-level CRC covers the compressed file. The final chunk acknowledgement includes the last chunk index.

The Android capture attempt used PCAPdroid in local VPN mode, filtered to Insta360. The capture recorded other app traffic but showed no packets on TCP port 8899 during the attempt to open the image picker. The stock Android shell was not allowed to execute the system tcpdump. Do not treat the VPN capture as evidence of the upload wire format.

## Static upload findings

- `MediaTransferManager.uploadImagesOnApStreaming` explicitly identifies an AP streaming path. `FileUploader`, `FileChunk`, and `FileDataAck` are in the accessory SDK.
- Delivery log strings distinguish batch upload, `SET_DISPLAY_LIST`, `COMMIT_DISPLAY_LIST`, and `SET_CURRENT_PLAYING_MEDIA (0x101D)`. This identifies separate operations, not their wire order or payload layouts. Another log associates `0x102A` with a media ID but does not establish its role.
- The inspected China Android build (2.36.6) exposes a single class to a standard DEX parser, `com.ashield.Stub`, which loads native libraries. Names and log strings are visible in the packaged data; ordinary DEX disassembly of that outer file does not expose the uploader method bodies.
- The China and global download pages index the same 2.36.6 APK URL. The official direct downloads for 2.36.5 and 2.36.0 also contain a single `classes.dex` and the Ashield libraries. Google Play lists 2.36.5, but its delivered base APK and splits have not been inspected; the matching version name does not establish matching packaging.

## iOS App Store build

The downloaded iPhone IPA is version 2.36.6 (build 34386, bundle ID `com.insta360.oner`). Its `INSKMPUmbrella.framework` contains the shared Toast upload code and Kotlin/Native symbols for `DefaultCodec`, `FileUploader`, `FileChunk`, and `FileDataAck`. Both this framework and the main executable have `cryptid=1`. Readable symbols expose typed constructors (e.g. `FileChunk(UInt, ByteArray, UShort)` and `FileDataAck(UInt, FileAckType)`), but those signatures do not establish serialized field order or encoding.
