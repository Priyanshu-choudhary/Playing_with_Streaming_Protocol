
-----


### 📡 Playing on Local LAN with Different Settings (RTP/RTSP)

This section provides pipelines for testing high-performance video streaming over a local area network (LAN) using **RTP** (direct push) and **RTSP** (client/server model).

-----

### 1\. RAW RTP Streaming over UDP (Connectionless Push)

This uses **UDP** for maximum speed and minimal latency on a stable local network. Ensure you replace the placeholder IP addresses (`host=...`) with the actual IP of the receiving PC.

#### **PC Receiver Pipeline (H.264)**

This is the standard pipeline to receive the **H.264** stream.

```bash
# Must run first. Listens for the H.264 RTP stream on port 5000.
gst-launch-1.0 -v udpsrc port=5000 caps="application/x-rtp, media=video, encoding-name=H264, payload=96" ! \
  rtph264depay ! avdec_h264 ! autovideosink sync=false
```

#### **Transmitter Pipelines (RTP H.264)**

| Device | Source | Pipeline |
| :--- | :--- | :--- |
| **Jetson (CSI Camera)** | Hardware-accelerated H.264 encoding. | `gst-launch-1.0 nvarguscamerasrc ! nvvidconv flip-method=0 ! 'video/x-raw(memory:NVMM), width=1280, height=720, format=NV12, framerate=30/1' ! nvv4l2h264enc bitrate=4000000 ! h264parse ! rtph264pay config-interval=1 pt=96 ! udpsink host=192.168.1.3 port=5000 sync=false async=false` |
| **Jetson (WebCam)** | Using a standard V4L2 USB camera. | `gst-launch-1.0 v4l2src device=/dev/video0 ! video/x-h264, width=1280, height=720, framerate=30/1 ! h264parse ! rtph264pay pt=96 ! udpsink host=10.185.130.116 port=5000` |
| **Raspberry Pi** | Using the software H.264 encoder (`x264enc`). | `gst-launch-1.0 v4l2src device=/dev/video0 ! video/x-raw, width=640, height=480, framerate=30/1 ! videoconvert ! x264enc tune=zerolatency bitrate=1000 speed-preset=ultrafast ! rtph264pay ! udpsink host=10.185.130.116 port=5000` |

-----

### 2\. RTSP (GStreamer RTSP Server) — Better Method for LAN

**RTSP** is generally a **BETTER METHOD** for LAN streaming because it allows the client to **control** the stream (play/pause) and handles the connection handshake, making the setup more robust than raw UDP/RTP.

#### **RTSP Server Example (Transmitter/Jetson)**

This pipeline sets up the Jetson as an RTSP server, streaming from a standard V4L2 device.

```bash
# Server runs on the Jetson, streaming H.264 @ 640x480.
gst-rtsp-launch \
"( v4l2src device=/dev/video0 ! \
  video/x-raw, width=640, height=480, framerate=30/1 ! \
  videoconvert ! \
  x264enc tune=zerolatency bitrate=1000 speed-preset=ultrafast ! \
  rtph264pay name=pay0 pt=96 )"
```

#### **RTSP Client Example (Receiver/PC)**

The PC connects to the server's IP and port.

```bash
# Client connects to the RTSP URL on the Jetson.
gst-launch-1.0 -v rtspsrc location=rtsp://10.185.130.116:8554/cam1 ! decodebin ! autovideosink
```

-----

### 3\. ✅ H.265 (HEVC) Hardware Encoder RTP on Jetson

To maximize efficiency and quality at low bitrates, use the Jetson's powerful **H.265 (HEVC)** hardware encoder.

> **Note on Codecs:**
>
>   * **HEVC** and **H.265** are the SAME thing.
>   * **AVC** or **MPEG-4 Part 10** is the SAME as **H.264**.
>   * **MPEG-H Part 2** is another name for **H.265 (HEVC)**.
>   * The Jetson uses **`nvv4l2h265enc`** instead of `nvv4l2h264enc`.

#### **H.265 Transmitter Pipelines (Jetson)**

##### **✅ 1. LOW-BANDWIDTH / LOW-LATENCY PIPELINE (500 kbps, 720p, 15 FPS, HEVC)**

```bash
gst-launch-1.0 v4l2src device=/dev/video0 ! \
  image/jpeg, width=1280, height=720, framerate=30/1 ! \
  jpegdec ! \
  videorate ! video/x-raw,framerate=15/1 ! \
  nvvidconv ! 'video/x-raw(memory:NVMM), format=NV12' ! \
  nvv4l2h265enc bitrate=500000 control-rate=1 maxperf-enable=1 \
    preset-level=1 iframeinterval=15 insert-sps-pps=1 ! \
  h265parse ! rtph265pay pt=96 ! \
  udpsink host=10.170.119.113 port=5000 sync=false async=false
```

##### **✅ 2. HIGH-BANDWIDTH / BEST QUALITY Pipeline for 1080p**

*(Try 2 Mbps and 15 FPS first for initial stability.)*

```bash
gst-launch-1.0 v4l2src device=/dev/video0 ! \
  image/jpeg, width=1920, height=1080, framerate=30/1 ! \
  jpegdec ! \
  videorate ! video/x-raw,framerate=15/1 ! \
  nvvidconv ! 'video/x-raw(memory:NVMM), format=NV12' ! \
  nvv4l2h265enc bitrate=2000000 maxperf-enable=1 \
    iframeinterval=45 preset-level=1 control-rate=1 \
    insert-sps-pps=1 qp-range="18,35:18,35:18,35" ! \
  h265parse ! rtph265pay pt=96 ! \
  udpsink host=10.170.119.113 port=5000
```

#### **PC Receiver for H.265 Streams**

##### **⭐ Normal Receiver (without stats):**

```bash
gst-launch-1.0 -v udpsrc port=5000 caps="application/x-rtp, media=video, encoding-name=H265, payload=96" ! rtph265depay ! h265parse ! avdec_h265 ! autovideosink sync=false
```

##### **⭐ Receiver With FPS, Bitrate, and Frame Size Stats:**

```bash
gst-launch-1.0 -v udpsrc port=5000 caps="application/x-rtp, media=video, encoding-name=H265, payload=96" ! rtph265depay ! h265parse ! avdec_h265 ! videoconvert ! fpsdisplaysink text-overlay=true sync=false
```

-----

# 🎥 Jetson Live Streaming Pipelines & Low-Latency Relay

This repository provides consolidated GStreamer pipelines for high-performance, low-latency live streaming from NVIDIA Jetson devices (Nano, Xavier, Orin, etc.), leveraging the device's hardware encoders.

## 🎯 Primary Goal: Ultra-Low Latency Setup (Jetson -\> SRT -\> OME -\> VLC/Browser)

The ideal setup for reliable, ultra-low latency streaming over the public internet is to use **SRT** (Secure Reliable Transport) for the ingest, as it is built on UDP but adds necessary reliability. We will use **OvenMediaEngine (OME)** as the relay server to handle the stream, and a standard player like **VLC** for the final playback.

### **Architecture Flow**

$$\text{Jetson (Sender)} \xrightarrow[\text{H.265/MPEG-TS/SRT}]{\text{Ingest}} \text{OvenMediaEngine (Relay Server)} \xrightarrow[\text{HLS/LLHLS/WebRTC}]{\text{Egress}} \text{Laptop/Mobile (VLC/Browser)}$$

### **1. OvenMediaEngine (OME) Server Setup**

OME can be easily deployed on an AWS/DigitalOcean/Vultr VPS instance using Docker. OME listens on **UDP Port 9999** for incoming SRT streams by default.

#### **OME Configuration Checklist**

  * **Ingest Protocol:** Ensure the SRT provider is enabled (default port: 9999/UDP).
  * **Firewall/Security Group:** You **must** open **UDP Port 9999** for incoming connections from your Jetson's public IP address.
  * **SRT Stream ID:** OME can classify multiple streams on the same port using a `streamid`. This is highly recommended.

### **2. Jetson Transmitter Pipeline (SRT to OME)**

This pipeline uses the efficient **H.265 (HEVC)** hardware encoder (`nvv4l2h265enc`) and wraps it into an **MPEG-TS** container, which is standard for SRT.

| Component | Function |
| :--- | :--- |
| `nvv4l2h265enc` | Hardware-accelerated H.265 encoding. |
| `h265parse` | Ensures the elementary stream is correctly formatted. |
| `mpegtsmux` | Packages the video stream into a Transport Stream, required for SRT. |
| `srtsink` | Transports the data reliably over UDP, using the SRT protocol. |

```bash
# SENDER: Jetson CSI Camera (H.265/HEVC @ 720p, 15 FPS, 500 kbps)
# NOTE: Replace OME_PUBLIC_IP and the streamid in the URI
gst-launch-1.0 nvarguscamerasrc ! \
  'video/x-raw(memory:NVMM), width=1280, height=720, format=NV12, framerate=30/1' ! \
  nvvidconv ! 'video/x-raw(memory:NVMM), format=NV12' ! \
  nvv4l2h265enc bitrate=500000 maxperf-enable=1 control-rate=1 insert-sps-pps=1 ! \
  h265parse ! \
  mpegtsmux name=mux ! \
  srtsink uri="srt://OME_PUBLIC_IP:9999?mode=caller&streamid=live/app/jetsonstream" latency=100000 (100ms)
```

**Key Option:** `latency=100000` sets the SRT latency buffer to 100 milliseconds (ms), a good low-latency starting point.

### **3. Receiver Playback (VLC/FFplay)**

You can play the SRT stream directly in **VLC Media Player** or `ffplay` on your PC for the lowest latency before OME processing.

```bash
# RECEIVER: PC/Laptop (VLC or FFplay)
# Open VLC -> Media -> Open Network Stream: srt://OME_PUBLIC_IP:9999?mode=listener&streamid=live/app/jetsonstream
# Or using GStreamer:
gst-launch-1.0 srtsrc uri="srt://OME_PUBLIC_IP:9999?mode=listener&streamid=live/app/jetsonstream" ! \
  tsdemux ! h265parse ! avdec_h265 ! autovideosink sync=false
```

-----

## 🚀 Jetson GStreamer Pipeline Catalog

These are optimized pipelines utilizing NVIDIA hardware acceleration (`nvv4l2h26*enc`) for low latency.

### **A. Low-Latency RTP (Direct to Receiver)**

This setup is ideal for LAN, or for testing direct UDP transport to an internet server *before* adding SRT/OME.

| Pipeline | Target | Transmitter (Jetson CSI Cam) | Receiver (PC) |
| :--- | :--- | :--- | :--- |
| **H.264 (AVC)** | 720p @ 4 Mbps | `nvarguscamerasrc ! ... ! nvv4l2h264enc ! h264parse ! rtph264pay pt=96 ! udpsink host=PC_IP port=5000 sync=false` | `udpsrc port=5000 caps="..." ! rtph264depay ! avdec_h264 ! autovideosink sync=false` |
| **H.265 (HEVC)** | 720p @ 500 kbps | **Low-Bandwidth Pipeline:** `... ! nvv4l2h265enc bitrate=500000 maxperf-enable=1 ... ! h265parse ! rtph265pay pt=96 ! udpsink host=PC_IP port=5000 sync=false` | `udpsrc port=5000 caps="..." ! rtph265depay ! h265parse ! avdec_h265 ! autovideosink sync=false` |
| **H.265 (HEVC)** | 1080p @ 2 Mbps | **High-Quality Pipeline:** `... ! nvv4l2h265enc bitrate=2000000 maxperf-enable=1 ... ! h265parse ! rtph265pay pt=96 ! udpsink host=PC_IP port=5000` | `udpsrc port=5000 caps="..." ! rtph265depay ! h265parse ! avdec_h265 ! autovideosink sync=false` |

**Note on Caps (`caps="..."`):** You must define the correct caps on the receiver: `application/x-rtp, media=video, encoding-name=H265, payload=96`.

### **B. GStreamer RTSP Server (Simple Push/Pull)**

A simple local server for testing or LAN streaming. The server manages the stream, and the client simply connects to a URL.

```bash
# 1. Jetson RTSP Server Example (WebCam Input)
# Runs on the Jetson, listening on port 8554
gst-rtsp-launch "( v4l2src device=/dev/video0 ! video/x-raw, width=640, height=480 ! videoconvert ! x264enc tune=zerolatency ! rtph264pay name=pay0 pt=96 )"

# 2. RTSP Client Example (PC/Laptop/VLC)
gst-launch-1.0 -v rtspsrc location=rtsp://JETSON_IP:8554/streamName ! rtph264depay ! avdec_h264 ! autovideosink
```

-----

## ⚙️ Key Encoder Parameters for Low Latency

When using `nvv4l2h26*enc`, these parameters are crucial for minimizing delay:

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| `maxperf-enable` | `1` | Puts the hardware engine into its maximum performance state, significantly reducing encoding time. **Crucial for low latency.** |
| `control-rate` | `1` (Constant Bitrate) | Provides a steady stream, simplifying network management. Use `0` for Variable Bitrate. |
| `iframeinterval` | Low Value (e.g., `15` or `30`) | Controls the Key Frame (I-frame) interval. Lower values improve stream recoverability but slightly increase bitrate. |
| `insert-sps-pps` | `1` | Ensures the decoder setup information is inserted frequently, improving stream reliability. |
| `sync` | `false` | **Always** set this on the sending `udpsink` (or `srtsink`) to prevent GStreamer from slowing the pipeline down to match the clock of the source. |

-----

## ⚡ Streaming Protocol Comparison

| Feature | RTP (UDP) | RTMP (TCP) | SRT (UDP-based) | LLHLS / WebRTC (HTTP/UDP) |
| :--- | :--- | :--- | :--- | :--- |
| **Transport** | UDP | TCP | UDP (Reliable) | HTTP(s) / UDP |
| **Reliability** | Unreliable (Packet loss possible) | High (Guaranteed delivery) | High (ARQ retransmission) | High |
| **Latency** | **Lowest** (Sub-second, but fragile) | High (5-30 seconds) | **Very Low** (Sub-second to 2 seconds) | Low (1-5 seconds for LLHLS), **Ultra-Low** (Sub-second for WebRTC) |
| **Use Case** | LAN or controlled networks. | Ingest to legacy platforms. | **Internet Ingest (Recommended)** | **Final Delivery to Browser/Mobile** |

-----

Would you like me to check any specific pipeline commands for GStreamer syntax, or help you find a diagram illustrating a streaming architecture?
