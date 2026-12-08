# Omni-Kernel Distributed AI Layer

**A distributed edge-AI prototype for tracking, gaze estimation, and seismic analysis.**

Omni-Kernel demonstrates how multiple low-cost AI workloads can communicate over a local IPv4 network while keeping computation distributed across edge devices.

## What it does

- Runs YOLOv8-based object and person tracking
- Uses MediaPipe Face Mesh for sub-pixel iris and gaze analysis
- Applies FFT-based signal processing to seismic telemetry
- Exchanges live data over IPv4 UDP sockets
- Logs telemetry using compact high-dimensional vector representations

## Technologies

- Python
- YOLOv8
- OpenCV
- MediaPipe
- NumPy
- Fast Fourier Transform processing
- UDP networking

## Project structure

- `OmniKernel_Matrix_Logs.txt` — example distributed telemetry and system logs
- `README.md` — project overview

The repository also serves as the combined documentation surface for the broader distributed assistive ecosystem represented by the linked edge-AI projects.

## Use cases

- Caregiver assistance and person tracking
- Gaze-controlled interaction for accessibility
- Distributed sensor telemetry
- Low-cost seismic monitoring and landslide risk research

## License

MIT License.
