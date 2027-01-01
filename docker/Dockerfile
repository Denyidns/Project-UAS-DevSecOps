# Build context adalah root proyek, bukan folder docker/.

# ---- Stage 1: Builder (boleh besar, berisi tool compile) ----
FROM python:3.12-alpine AS builder
WORKDIR /build
ENV PIP_DISABLE_PIP_VERSION_CHECK=1
RUN apk add --no-cache build-base libffi-dev
RUN python -m venv /opt/venv
COPY app/requirements.txt app/requirements.txt
RUN /opt/venv/bin/python -m pip install --no-cache-dir -r app/requirements.txt

# ---- Stage opsional: Unit Test ----
FROM builder AS test
COPY requirements-test.txt pytest.ini ./
RUN /opt/venv/bin/python -m pip install --no-cache-dir -r requirements-test.txt
COPY app/ app/
COPY tests/ tests/
CMD ["/opt/venv/bin/python", "-m", "pytest"]

# ---- Stage 2: Production / Runtime (minimal, non-root, tanpa build tools) ----
FROM python:3.12-alpine AS runtime
ENV PATH="/opt/venv/bin:$PATH" PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /srv
RUN addgroup -g 10001 -S nadi \
  && adduser -u 10001 -S -G nadi -H nadi \
  && mkdir -p /var/log/nadi \
  && chown -R nadi:nadi /var/log/nadi
COPY --from=builder /opt/venv /opt/venv
COPY app/ app/
USER nadi
EXPOSE 5000
HEALTHCHECK --interval=15s --timeout=8s --start-period=15s --retries=3 \
  CMD ["python", "-c", "import urllib.request as u; u.urlopen('http://127.0.0.1:5000/health', timeout=7).close()"]
# Satu worker agar seluruh permintaan masuk ke registry Prometheus yang sama.
CMD ["gunicorn", "--no-control-socket", "--bind", "0.0.0.0:5000", "--workers", "1", "--threads", "4", "--access-logfile", "-", "--error-logfile", "-", "app:create_app()"]