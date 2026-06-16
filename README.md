# my-cortex-tool

A Cortex tool service built with Flask.

## Development

Install dependencies:
```bash
pip install -r requirements.txt
```

Run locally:
```bash
python server.py
```

## Docker

Build and run:
```bash
docker build -t my-cortex-tool .
docker run -p 8080:8080 my-cortex-tool
```

## Kubernetes

Deploy to your cluster:
```bash
kubectl apply -f k8s/
```

## Endpoints

- `GET /` — Service info
- `GET /health` — Health check
