FROM python:3.14-slim@sha256:6d1ef73b35eb9aa9e2e268517bc82e2e8ec7a74dbac397b46c70b020331084d0
# The hash-locked PyYAML dependency requires Python 3.14 wheels.

# Install system dependencies for D-Bus
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    dbus \
    gir1.2-glib-2.0 \
    libcairo2-dev \
    libdbus-1-dev \
    libgirepository-2.0-dev \
    libglib2.0-dev \
    pkg-config \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Install Python dependencies
COPY requirements.txt requirements-build.txt requirements-cairo.txt ./
RUN pip install --no-cache-dir --only-binary=:all: --require-hashes -r requirements-build.txt \
    && pip install --no-cache-dir --only-binary=:all: --no-binary=pycairo \
        --no-build-isolation --require-hashes -r requirements-cairo.txt \
    && pip install --no-cache-dir --only-binary=:all: --no-binary=dbus-python,pygobject,pycairo \
        --no-build-isolation --require-hashes -r requirements.txt

# Copy application
COPY src/ ./src/
# Verify host bindings before switching to the non-root runtime user.
RUN python -c "import src.mqtt_to_dbus" \
    && useradd -m -u 1000 appuser \
    && chown -R appuser:appuser /app
USER appuser

ENTRYPOINT ["python", "-m", "src.mqtt_to_dbus"]
CMD ["-c", "/app/config.yaml"]
