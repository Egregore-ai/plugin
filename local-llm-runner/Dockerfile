FROM python:3.9-slim

# Install system dependencies required for RKLLM
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        libgomp1 \
        wget \
        curl \
        sudo \
        git \
        build-essential \
    && rm -rf /var/cache/apt/archives /var/lib/apt/lists/*

WORKDIR /opt/rkllama

# Copy library files (RKLLM runtime libraries)
COPY ./lib /opt/rkllama/lib

# Copy source code
COPY ./src /opt/rkllama/src

# Copy other essential files
COPY requirements.txt README.md LICENSE *.sh *.py /opt/rkllama/

# Set up the RKLLAMA environment
RUN mkdir -p ~/RKLLAMA \
    && cp -r /opt/rkllama/* ~/RKLLAMA/ \
    && pip3 install --no-cache-dir -r ~/RKLLAMA/requirements.txt \
    && chmod +x ~/RKLLAMA/setup.sh \
    && chmod +x ~/RKLLAMA/client.sh \
    && chmod +x ~/RKLLAMA/server.sh \
    && chmod +x ~/RKLLAMA/uninstall.sh

# Create models directory
RUN mkdir -p ~/RKLLAMA/models

# Set library path to include RKLLM libraries
ENV LD_LIBRARY_PATH=/root/RKLLAMA/lib:${LD_LIBRARY_PATH}

# Expose the API port
EXPOSE 8080

# Default command to start the server
CMD ["python3", "-u", "/root/RKLLAMA/server.py", "--target_platform", "rk3588"]
