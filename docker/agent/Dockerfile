FROM python:3.12.16-slim
WORKDIR /app
RUN useradd --create-home --uid 1000 --shell /usr/sbin/nologin appuser \
    && pip install --no-cache-dir fastapi uvicorn openai "tappass>=0.12.0,<0.13"
COPY --chown=appuser:appuser main.py .
USER appuser
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
