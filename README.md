## How to Run
### Option 1: Docker
```bash
$ docker network create microservices
```

```bash
$ docker build . -f recommendations/Dockerfile -t recommendations
$ docker run -p 127.0.0.1:50051:50051/tcp --network microservices --name recommendations recommendations
```

```bash
$ docker build . -f marketplace/Dockerfile -t marketplace
$ docker run -p 127.0.0.1:5000:5000/tcp --network microservices -e RECOMMENDATIONS_HOST=recommendations marketplace
```

### Option 2: docker-compose
```bash
$ docker-compose build
$ docker-compose up
$ docker-compose exec marketplace pytest marketplace_integration_test.py
```

### Option 3: Kubernetes
```bash
$ kubectl apply -f kubernetes.yaml
```
