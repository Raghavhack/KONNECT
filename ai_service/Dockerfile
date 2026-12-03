FROM python:3.11-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

# System dependencies for PyTorch/gRPC/scientific packages
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    curl \
    && rm -rf /var/lib/apt/lists/*

COPY ai_service/requirements.txt ./requirements.txt
RUN pip install --upgrade pip && \
    pip install -r requirements.txt && \
    pip install pcst-fast && \
    python -m spacy download en_core_web_sm

# Copy shared proto and ai_service source
COPY shared/proto /app/shared/proto
COPY ai_service /app

# Generate gRPC Python stubs if proto exists
RUN if [ -f /app/shared/proto/intelligence.proto ]; then \
      mkdir -p /app/app/grpc && \
      python -m grpc_tools.protoc -I/app/shared/proto \
        --python_out=/app/app/grpc \
        --grpc_python_out=/app/app/grpc \
        /app/shared/proto/intelligence.proto || true; \
    fi

EXPOSE 8000 50051

CMD ["python", "-m", "app.main"]

