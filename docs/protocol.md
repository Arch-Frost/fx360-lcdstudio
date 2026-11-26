# Observed HID protocol

This unofficial profile was reconstructed from the existing FX240 HID prototype and checked against generated packets and controlled USB output. No code or tests from the abandoned AIO Control Center project are used. Missing historical deductions are not reconstructed as facts.

## Framing

| Offset | Length | Content |
| --- | --- | --- |
| 0 | 8 | `43 52 54 00 00 44 52 41` (`CRT\0\0DRA`) |
| 8 | 4 | Big-endian length: 32 + JPEG size, excluding padding and hidraw prefix |
| 12 | 1 | `B1`, meaning unknown |
| 13 | 19 | Observed zeros, semantics unknown |
| 32 | Variable | RGB JPEG, 240 × 240 |
| JPEG end | 0–1023 | Zero padding to a multiple of 1024 |

The padded message is split into 1024-byte payloads. Each Linux `os.write` receives `00 + payload` (1025 bytes). The leading byte follows hidraw's report-number convention and is excluded from the DRA length. See the [kernel hidraw documentation](https://docs.kernel.org/hid/hidraw.html); the convention alone does not establish this device's complete descriptor.

Before opening a device, the sender rejects paths other than `/dev/hidrawN`. It then verifies HID bus type 3 (USB), VID `0x2000`, and PID `0x3000` using `HIDIOCGRAWINFO`, rejects regular files/symlinks, and takes a cooperative lock. Matching IDs do not establish compatibility with every interface or revision. The default rotation is 180 degrees and remains configurable.

## FX360 LCD interface

On one FX360 LCD under Arch Linux, the display enumerates as `2000:3000` ("HOTSPOTEKUSB HID DEMO", `bcdDevice` 0.02, bus-powered, 450 mA) with a single HID interface bound to `hid-generic`. It has an interrupt OUT endpoint of 1024 bytes and an interrupt IN endpoint of 512 bytes. Its 54-byte report descriptor declares a vendor-defined page (`0xFFA0`) without report IDs: a 512-byte input report and a 1024-byte output report. That matches the framing above, including the leading zero report-number byte per write. Studio's `DRA` images subsequently displayed on this unit after `DIS` mode entry (below), and a `LIG` level of 100 in Studio's framing raised the backlight. No capture of the official application was made on the FX360.

## Verification and limits

The modular sender matched the prototype's packets for 240/240 checked frames. A subsequent controlled capture matched all 24 expected 1024-byte reports for a two-frame trial, with successful USB completions and no truncation. Aggregate verification and encoding settings are in [evidence.json](evidence.json). No raw capture or personal image is distributed.

An older capture had a one-byte-short final payload and an inconsistent JPEG boundary; it is not exact-validation evidence. The controlled trial did not reproduce that discrepancy, and the historical cause remains unknown.

The meaning of `B1`, full descriptor semantics, initial device-state requirements, buffering, acknowledgements, refresh synchronization, size/rate limits, and firmware commands remain unknown. Host-call acceptance and USB completion do not prove optical presentation or absence of panel losses. Full PC shutdown was tested without verifying removal of USB standby power, so independence from earlier vendor initialization is not established.

Use `examples/compare_usb_capture.py` for controlled payload comparisons and `tests/test_fx360.py` for framing regressions. Keep captures private and inspect only the intended LCD traffic. Never treat a small diagnostic code region as proof of a complete tear-free LCD frame.

## Additional official-session observations (unreleased)

A private Linux usbmon recording of the official application in a Windows VM contained 720 complete DRA images. All reconstructed messages had the same 32-byte header layout, including `B1` and zero reserved bytes, and decoded to 240 × 240 JPEGs. All 2558 output submissions, including other message types, carried 1024-byte payloads; no captured packets were truncated. These are observations from one session, not a complete protocol specification.

The animation segment contained 555 image submissions at approximately 19.95 host frames/s. Its median first-to-last report submission span was approximately 0.328 ms, without the fixed 2 ms inter-report sleeps used by Studio. Host scheduling was irregular and the VM is an uncontrolled variable. These are host USB submission timings, not optical FPS or panel update durations. The sampled official JPEG used 4:2:0 chroma subsampling; Studio currently uses 4:4:4, so payload size and encoding are not matched.

Additional observed CRT tokens were `DIS`, `LIG`, `CON`, `CLE`, and `HAN`. Three `CON` submissions occurred about ten seconds apart. Their names and timing do not establish their semantics, and Studio does not replay them. Five interrupt-IN requests remained pending until cancellation, without payload responses; the session therefore provides no evidence of a per-image acknowledgement on that endpoint. Initial HID control requests also occurred and must not be confused with presentation acknowledgements.

Six packets for a different USB address were excluded before protocol analysis. The original capture, filtered derivative, JPEGs, detailed traces, and environment metadata remain private and are not repository assets. No new device commands or output defaults were introduced from these observations.

The focused [tearing investigation](tearing.md) separates spatial discontinuities from fading and timing irregularity and records the limits of the subsequent static software review.

## Display mode entry

Studio sends one `DIS` report each time it opens LCD output, before any brightness or image report: `CRT\0\0DIS`, zero-padded to 1024 bytes. SignalRGB's `ID-Cooling-FX-LCD` plugin sends the same report, followed by a `LIG` brightness report, when it initializes the device. When it shuts down, it sends `CRT\0\0CLE` with `44 43` at offsets 10–11, then `CRT\0\0HAN`.

On one FX360 LCD, after SignalRGB's shutdown sequence, Studio opened the device and streamed `DRA` images for over a minute without write errors, but the panel showed nothing. After a single `DIS` report, the next image appeared immediately and later Studio sessions displayed normally. `HAN` therefore appears to return the panel to its standalone mode, and `DIS` to re-enter host image mode. These meanings are inferred from that one trial and the plugin's usage, not from a specification. Studio does not send `CLE` or `HAN`.

## Display brightness

A separate official-app capture contained 39 brightness reports. The 1024-byte payload starts with `CRT\0\0LIG` at offsets 0–7, followed by two zero bytes and one level byte at offset 10. The remaining bytes were zero. Observed levels ranged from 0 to 100. At levels 0 and 100, 39 distinct JPEG payloads were identical byte for byte across both levels. The owner observed the LCD dim and brighten as the official setting changed.

In a standalone Linux trial on one FX240, the sender uploaded one fixed image, then sent the captured report payloads for 100 → 50 → 100 using the verified hidraw transport. The owner confirmed visible dimming and recovery with the image held fixed. In the Studio editor trial on the same unit, the owner reported that level 0 dimmed the panel while the content remained visible. Switching between two designs with different saved levels visibly changed the brightness. These trials did not measure luminance or establish device persistence across suspend, reboot, or power loss. The capture and local trial script are outside the repository.
