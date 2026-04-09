# gopro-webcam

Use your GoPro Hero 13 Black as a webcam on macOS — without the broken official app.

## The Problem

The official [GoPro Webcam](https://apps.apple.com/us/app/gopro-webcam/id6477835262) app is broken on macOS Sequoia. It shows a blue dot (connected) but outputs a black screen. This is a [known issue](https://github.com/gopro/OpenGoPro/issues/603) that GoPro closed as "not planned."

## How This Works

This script bypasses the official app entirely. It uses the [OpenGoPro API](https://gopro.github.io/OpenGoPro/) over USB to start a preview stream from the camera, then displays it in a low-latency window using `ffplay`. You can then capture this window in OBS and use OBS Virtual Camera to pipe it into Zoom, Google Meet, or any other video app.

The stream is 1080p HEVC over MPEG-TS/UDP. The script disables audio sync and buffering to minimize latency.

## Requirements

- GoPro Hero 13 Black (may work with Hero 9-12, not tested)
- macOS (tested on Sequoia 15.x)
- USB-C data cable (not charge-only — the one that comes with iPhone works fine)
- [ffmpeg](https://formulae.brew.sh/formula/ffmpeg) (`brew install ffmpeg`)
- [OBS](https://obsproject.com/) (for virtual camera output)

## Install

```bash
# Clone the repo
git clone https://github.com/glebis/gopro-webcam.git
cd gopro-webcam

# Copy to PATH
cp gopro-webcam /usr/local/bin/
chmod +x /usr/local/bin/gopro-webcam
```

Or just download the script:

```bash
curl -o /usr/local/bin/gopro-webcam https://raw.githubusercontent.com/glebis/gopro-webcam/main/gopro-webcam
chmod +x /usr/local/bin/gopro-webcam
```

## Usage

1. Connect your GoPro to your Mac via USB-C
2. Run:

```bash
gopro-webcam
```

This will:
- Auto-detect the GoPro on the USB network interface
- Start the preview stream via OpenGoPro API
- Open a low-latency preview window titled "GoPro Webcam"

3. In OBS:
   - Add source → **Window Capture** → select **"GoPro Webcam"**
   - Click **Start Virtual Camera**
4. In Zoom/Meet/etc., select **OBS Virtual Camera** as your camera

### Commands

```bash
gopro-webcam          # Start (default)
gopro-webcam stop     # Stop stream and close preview
gopro-webcam status   # Check if running
```

## Latency

The preview stream has near-real-time latency (~100-200ms). This is achieved by:
- Disabling audio sync (`-an`)
- Resetting presentation timestamps (`-vf setpts=0`)
- Disabling buffering (`-fflags nobuffer -flags low_delay`)
- Dropping frames when decoder is behind (`-framedrop`)

If you need lower latency, an HDMI capture card (Elgato Cam Link or similar) with the GoPro Media Mod is the way to go — but that requires extra hardware.

## Troubleshooting

**"GoPro USB network interface not found"**
- Make sure the GoPro is on and connected via USB-C
- Try a different USB-C cable (must support data, not just charging)
- Connect directly to the Mac, not through a hub
- Unplug and replug the cable

**"GoPro detected but not responding"**
- Disconnect and reconnect the USB cable
- Restart the GoPro

**Preview opens but no video**
- Wait a few seconds — the first keyframe takes a moment
- Run `gopro-webcam stop` then `gopro-webcam` to restart

**Port 8554 already in use**
- Close OBS or any other app that might be listening on that port
- Run `lsof -i :8554` to find the process

## How It Works (Technical)

1. When connected via USB-C, the GoPro creates a virtual network interface at `172.2x.1xx.0/24`. The camera is always at `.51`
2. The script hits `http://<gopro_ip>:8080/gopro/camera/stream/start` to begin streaming
3. The camera sends HEVC video as MPEG-TS over UDP on port 8554
4. `ffplay` receives and displays the stream with minimal buffering

This uses the OpenGoPro preview stream endpoint, which is separate from the webcam endpoint (`/gopro/webcam/start`) that returns HTTP 500 on Hero 13.

## License

MIT
