# Supported Superset release; update operating-system packages during builds.
FROM apache/superset:6.1.0

USER root
RUN apt-get update && apt-get upgrade -y && rm -rf /var/lib/apt/lists/*
RUN uv pip install --python /app/.venv/bin/python "psycopg2-binary>=2.9.10,<3"
USER superset
