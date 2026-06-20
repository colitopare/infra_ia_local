FROM node:20-bookworm-slim

RUN npm install -g --omit=dev n8n@latest

RUN apt-get update -y && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        python3 python3-pip \
        poppler-utils tesseract-ocr \
        ffmpeg exiftool && \
    rm -rf /var/lib/apt/lists/*

ENV PIP_BREAK_SYSTEM_PACKAGES=1

RUN pip install --no-cache-dir \
        "markitdown[all]==0.1.1"


# 3) repasser sous l’utilisateur non-root
USER root
# ---------------------------------------------------------------------------
# Au DEMARRAGE : créer /data/in /data/out, fixer les droits, lancer n8n
# ---------------------------------------------------------------------------
ENTRYPOINT ["sh","-c","\
    mkdir -p /data/in /data/out && \
    chown -R node:node /data && \
    exec gosu node n8n start \
  "]