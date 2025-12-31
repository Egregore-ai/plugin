# RKLLama - Docker Guide

RKLLama is a local LLM inference engine designed for Rockchip NPUs (RK3588/RK3576). This guide provides detailed instructions for running RKLLama using Docker.

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Docker Setup](#docker-setup)
- [Running the Container](#running-the-container)
- [Using the API](#using-the-api)
- [Managing Models](#managing-models)
- [Troubleshooting](#troubleshooting)

## Overview

RKLLama provides a local LLM inference solution that runs on Rockchip hardware with dedicated NPU support. The system includes:
- A Flask-based API server for model management and inference
- Support for .rkllm model files
- Streaming and non-streaming inference modes
- Model management via command-line interface
- Hugging Face model integration

## Prerequisites

- Docker installed on your system
- Rockchip hardware (RK3588 or RK3576) with proper drivers
- At least 4GB of RAM for model loading
- Sufficient storage space for models (varies by model size)

## Docker Setup

### Building the Docker Image

To build the RKLLama Docker image from source:

```bash
docker build -t rkllama:latest .
```

## Running the Container

### Basic Server Run

To run the RKLLama server in a Docker container:

```bash
docker run -d \
  --name rkllama-server \
  -p 8080:8080 \
  --privileged \
  -v rkllama_models:/root/RKLLAMA/models \
  rkllama:latest
```

### With Host Volume Mount

To persist models on the host system:

```bash
docker run -d \
  --name rkllama-server \
  -p 8080:8080 \
  --privileged \
  -v /path/to/host/models:/root/RKLLAMA/models \
  -v /lib/firmware:/lib/firmware \
  rkllama:latest
```

### With Rockchip NPU Access

For proper NPU access on Rockchip hardware:

```bash
docker run -d \
  --name rkllama-server \
  -p 8080:8080 \
  --privileged \
  --device=/dev/rknpu \
  -v /lib/firmware:/lib/firmware \
  -v rkllama_models:/root/RKLLAMA/models \
  rkllama:latest
```

### Environment Variables

The container supports the following environment variables:

- `CPU_MODEL`: Explicitly set the CPU model (rk3588 or rk3576). If not set, it will be detected automatically.

Example with explicit CPU model:

```bash
docker run -d \
  --name rkllama-server \
  -p 8080:8080 \
  --privileged \
  -e CPU_MODEL=rk3588 \
  -v rkllama_models:/root/RKLLAMA/models \
  rkllama:latest
```

## Using the API

Once the server is running, you can interact with it via the REST API:

### API Endpoints

- `GET /` - Health check endpoint
- `GET /models` - List available models
- `POST /load_model` - Load a model into memory
- `POST /unload_model` - Unload the current model
- `POST /generate` - Generate text from a prompt
- `POST /pull` - Download a model from Hugging Face
- `DELETE /rm` - Remove a model

### Example API Calls

List available models:
```bash
curl http://localhost:8080/models
```

Load a model:
```bash
curl -X POST http://localhost:8080/load_model \
  -H "Content-Type: application/json" \
  -d '{"model_name": "your-model-name"}'
```

Generate text:
```bash
curl -X POST http://localhost:8080/generate \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [
      {"role": "user", "content": "Hello, how are you?"}
    ],
    "stream": true
  }'
```

## Managing Models

### Adding Models

Models can be added in several ways:

1. **Download via API** (inside container):
   ```bash
   curl -X POST http://localhost:8080/pull \
     -H "Content-Type: application/json" \
     -d '{"model": "username/repo/model_file.rkllm"}'
   ```

2. **Manual placement** (via volume mount):
   - Place .rkllm files in the mounted models directory
   - Create a Modelfile in the model's directory with the required configuration

### Model Directory Structure

Models should be organized as follows:
```
~/RKLLAMA/models/
└── model-name/
    ├── model-file.rkllm
    └── Modelfile
```

The Modelfile should contain:
```
FROM="model-file.rkllm"
HUGGINGFACE_PATH="huggingface_repository"
SYSTEM="Your system prompt"
TEMPERATURE=1.0
```

## Docker Compose

For easier management, you can use docker-compose. Create a `docker-compose.yml` file:

```yaml
version: '3.8'
services:
  rkllama:
    build: .
    container_name: rkllama-server
    ports:
      - "8080:8080"
    privileged: true
    devices:
      - /dev/rknpu:/dev/rknpu
    volumes:
      - /lib/firmware:/lib/firmware
      - rkllama_models:/root/RKLLAMA/models
    environment:
      - CPU_MODEL=rk3588
    restart: unless-stopped

volumes:
  rkllama_models:
```

Run with:
```bash
docker-compose up -d
```

## Troubleshooting

### Common Issues

1. **NPU Access Denied**:
   - Ensure the container runs with `--privileged` flag
   - Verify NPU device is accessible: `ls -la /dev/rknpu`

2. **Model Loading Failures**:
   - Check that model files are in the correct format (.rkllm)
   - Verify Modelfile exists and is properly formatted
   - Ensure sufficient memory is available

3. **API Not Responding**:
   - Check container logs: `docker logs rkllama-server`
   - Verify port mapping is correct
   - Ensure the server has finished initializing

### Container Logs

Check the container logs for any issues:
```bash
docker logs rkllama-server
```

For real-time logs:
```bash
docker logs -f rkllama-server
```

### Resource Considerations

- Large models may require significant RAM (4GB+)
- The system sets resource limits for file descriptors (102400)
- Consider using swap space for larger models if running on systems with limited RAM

## Performance

The RKLLama server is optimized for Rockchip NPUs and includes:
- Hardware acceleration via NPU
- Streaming response support
- Token-based processing for efficiency
- Threading support for concurrent requests

## Security Considerations

- The container requires privileged access for NPU access
- The API runs on port 8080 by default
- Consider using authentication in production environments
- The server binds to all interfaces (0.0.0.0) by default