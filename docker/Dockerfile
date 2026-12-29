# Build context adalah akar proyek, bukan folder docker/.
FROM python:3.12-slim AS builder
WORKDIR /build
ENV PIP_DISABLE_PIP_VERSION_CHECK=1
RUN python -m venv /opt/venv
COPY app/requirements.txt app/requirements.txt
RUN /opt/venv/bin/python -m pip install --no-cache-dir -r app/requirements.txt

FROM builder AS test
COPY requirements-test.txt pytest.ini ./
RUN /opt/venv/bin/python -m pip install --no-cache-dir -r requirements-test.txt
COPY app/ app/
COPY tests/ tests/
CMD ["/opt/venv/bin/python", "-m", "pytest"]

FROM python:3.12-slim AS runtime
ENV PATH="/opt/venv/bin:$PATH" PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /srv
RUN groupadd --gid 10001 nadi && useradd --uid 10001 --gid nadi --no-create-home nadi
COPY --from=builder /opt/venv /opt/venv
COPY app/ app/
USER nadi
EXPOSE 5000
HEALTHCHECK --interval=15s --timeout=8s --start-period=15s --retries=3 \
  CMD ["python", "-c", "import urllib.request as u; u.urlopen('http://127.0.0.1:5000/health', timeout=7).close()"]
# Satu proses agar seluruh permintaan masuk ke registry Prometheus yang sama.
CMD ["gunicorn", "--no-control-socket", "--bind", "0.0.0.0:5000", "--workers", "1", "--threads", "4", "--access-logfile", "-", "app:create_app()"]
