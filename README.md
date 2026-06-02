# Hey, I'm Vinesh 👋

I got here through games.

Battlefield and War Thunder pulled me into the world of defense systems — 
Not as a joke — the radar systems in that game are genuinely 
simulated. Pulse-Doppler modes, notch filtering, TWS vs STT 
lock, chaff rejection. You cannot win at high tier without 
understanding what the buttons actually do. So I learned. 
And then I couldn't stop asking why it worked that way, and 
how, and what the real system looked like.

That question — *why does it work, and how* — is still the 
thing that drives everything I build.

It pulled me from radar into defense systems, from defense 
into edge compute, from edge compute into IoT security and 
ML infrastructure. Not a planned path. Just one honest 
question at a time.
## What I build

**Edge AI systems** that actually run on hardware —TensorRT pipelines on 
Jetson Nano, real-time object detection at 38+ FPS, Kalman-filtered 
tracking in dynamic environments. The constraint of limited compute 
is the interesting part.

**IoT security infrastructure** — a full OTA update system for Raspberry 
Pi fleets with a four-role TUF trust hierarchy, mutual TLS, HKDF-SHA256 
key derivation, and a Rust edge daemon that verifies every byte before 
anything runs. Built it because I wanted to understand what "secure by 
design" actually means in practice, not in theory.

**ML infrastructure** — a production-grade Voice of Customer pipeline: 
Rust/Axum ingestion gateway, Kafka message broker, 10-stage LangChain 
inference on a self-hosted LLM, Qdrant vector DB, deployed on k3s. 
Built to understand how real ML systems hold together under load.

## Current obsession
Real-time inference optimization on constrained hardware. 
Specifically — how much can you squeeze out of a Jetson before 
you have to change the architecture itself.

## Stack
Edge & Embedded  →  TensorRT · OpenCV · Jetson Nano · RPi · ESP32
Security         →  Rust · TUF · mTLS · HKDF · Ed25519
Infrastructure   →  Kubernetes · Kafka · Docker · Prometheus
ML               →  PyTorch · vLLM · LangChain · Qdrant · YOLO
Languages        →  Python · Rust · C++ · TypeScript

## Where I'm headed
Defense tech, robotics, or anything that puts intelligent systems 
into the physical world. Not chasing scale for its own sake — 
chasing systems that actually have to work when it matters.