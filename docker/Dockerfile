# syntax=docker/dockerfile:1.7
ARG PYTHON_IMAGE=python:3.12-slim-bookworm

# Build a local wheelhouse so the runtime image installs only pinned artifacts.
FROM ${PYTHON_IMAGE} AS wheelhouse
ENV PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_INPUT=1
WORKDIR /build
COPY requirements.lock .
RUN --mount=type=cache,target=/root/.cache/pip \
    python -m pip wheel --retries 5 --timeout 120 --no-deps --wheel-dir=/wheels -r requirements.lock

# Test stage: image build fails if integrity checks or unit tests fail.
FROM ${PYTHON_IMAGE} AS test
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PYTHONPATH=/app/src \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_INPUT=1
WORKDIR /app
COPY --from=wheelhouse /wheels /wheels
COPY requirements.lock .
RUN python -m pip install --no-cache-dir --no-index --find-links=/wheels --no-deps -r requirements.lock
COPY src/ /app/src/
COPY tests/ /app/tests/
COPY data/provisional/ /app/data/provisional/
RUN python -m unittest discover -s tests -v

# Minimal non-root runtime.
FROM ${PYTHON_IMAGE} AS runtime
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PYTHONHASHSEED=0 \
    PYTHONPATH=/app/src \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_INPUT=1
WORKDIR /app

COPY --from=wheelhouse /wheels /wheels
COPY requirements.lock /tmp/requirements.lock
RUN python -m pip install --no-cache-dir --no-index --find-links=/wheels --no-deps -r /tmp/requirements.lock \
    && rm -rf /wheels /tmp/requirements.lock

COPY --from=test --chown=10001:10001 /app/src/ /app/src/
COPY --from=test --chown=10001:10001 /app/data/provisional/ /app/data/provisional/

RUN groupadd --system --gid 10001 app \
    && useradd --system --uid 10001 --gid 10001 --create-home --home-dir /home/app app \
    && mkdir -p /app/results \
    && chown -R 10001:10001 /app/results /home/app

USER 10001:10001

ENTRYPOINT ["python", "-m", "shovan_article3"]
CMD ["reproduce", "--data-dir", "/app/data/provisional/paired_csvs", "--manifest", "/app/data/provisional/PAIR_DATA_MANIFEST.csv", "--output-dir", "/app/results", "--bootstrap-replicates", "100000"]
