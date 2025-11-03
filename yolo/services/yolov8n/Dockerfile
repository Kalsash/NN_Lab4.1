FROM nvidia/cuda:11.8.0-cudnn8-devel-ubuntu22.04

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV TZ=Europe/Moscow
ARG DEBIAN_FRONTEND=noninteractive

WORKDIR /app

RUN apt-get update && \
    apt-get install -y sudo systemd curl screen gnupg ffmpeg libsm6 libxext6 \
                       software-properties-common cmake build-essential && \
    add-apt-repository ppa:deadsnakes/ppa -y && \
    apt-get update && \
    apt-get install -y python3.10 python3.10-distutils python3.10-dev python3-pip build-essential && \
    rm -rf /var/lib/apt/lists/*

RUN ln -sf /usr/bin/python3.10 /usr/bin/python3 && \
    python3 -m pip install --upgrade pip

RUN pip install --no-cache-dir --upgrade typing_extensions

RUN pip install --no-cache-dir \
    torch==2.0.1 torchvision==0.15.2 torchaudio==2.0.2 \
    --index-url https://download.pytorch.org/whl/cu118

RUN pip install --no-cache-dir ultralytics==8.0.186

RUN pip install --no-cache-dir \
    tensorflow-cpu==2.13.0 \
    onnx==1.14.1

RUN pip install --no-cache-dir --no-build-isolation onnx2tf==1.22.3

CMD ["bash"]