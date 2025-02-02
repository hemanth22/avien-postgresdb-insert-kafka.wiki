Welcome to the avien-postgresdb-insert-kafka wiki!

# Deployment YAML file

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: bitroid-dev
  name: fastapi-kafka-postgresql
  annotations: {}
spec:
  selector:
    matchLabels:
      app: fastapi-kafka-postgresql
  replicas: 1
  template:
    metadata:
      labels:
        app: fastapi-kafka-postgresql
    spec:
      containers:
        - name: container
          image: 'quay.io/hemanth22/fastapi-kafka-postgresql:releasev1'
          ports:
            - containerPort: 8000
              protocol: TCP
          env:
            - name: postgres_database
              valueFrom:
                secretKeyRef:
                  name: avien-postgresql
                  key: postgres_database
            - name: avien-postgresql
              valueFrom:
                secretKeyRef:
                  name: avien-postgresql
                  key: postgres_hostname
            - name: postgres_password
              valueFrom:
                secretKeyRef:
                  name: avien-postgresql
                  key: postgres_password
            - name: postgres_port
              valueFrom:
                secretKeyRef:
                  name: avien-postgresql
                  key: postgres_port
            - name: postgres_username
              valueFrom:
                secretKeyRef:
                  name: avien-postgresql
                  key: postgres_username
      imagePullSecrets: []
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
  paused: false
```

# Service YAML

```yaml
apiVersion: v1
kind: Service
metadata:
  name: fastapi-kafka-postgresql
  namespace: bitroid-dev
spec:
  selector:
    app: fastapi-kafka-postgresql
  ports:
    - protocol: TCP
      port: 8000
      targetPort: 8000
```