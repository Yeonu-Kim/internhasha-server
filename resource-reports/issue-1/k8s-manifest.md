# Kubernetes Manifest for internhasha

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: internhasha-sa
  namespace: <NAMESPACE>
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::<ACCOUNT_ID>:role/internhasha-OnPodProd
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: internhasha
  namespace: <NAMESPACE>
  labels:
    app: internhasha
spec:
  replicas: 1
  revisionHistoryLimit: 4
  selector:
    matchLabels:
      app: internhasha
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
  template:
    metadata:
      labels:
        app: internhasha
    spec:
      serviceAccountName: internhasha-sa
      nodeSelector:
        kubernetes.io/arch: arm64
        phase: prod
      tolerations:
        - effect: NoSchedule
          key: phase
          operator: Equal
          value: prod
      containers:
        - name: internhasha
          image: <ACCOUNT_ID>.dkr.ecr.ap-northeast-1.amazonaws.com/internhasha-prod/server:<IMAGE_TAG>
          ports:
            - containerPort: 8080
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: "prod"
            - name: SPRING_DATASOURCE_URL
              value: "<REPLACE_ME>"
            - name: SPRING_DATASOURCE_USERNAME
              value: "<REPLACE_ME>"
            - name: SPRING_DATASOURCE_PASSWORD
              value: "<REPLACE_ME>"
            - name: SPRING_DATA_REDIS_HOST
              value: "<REPLACE_ME>"
            - name: SPRING_DATA_REDIS_PORT
              value: "6379"
            - name: SPRING_DATA_REDIS_DATABASE
              value: "4"
            - name: SPRING_MAIL_USERNAME
              value: "<REPLACE_ME>"
            - name: SPRING_MAIL_PASSWORD
              value: "<REPLACE_ME>"
            - name: AMAZON_AWS_ACCESSKEY
              value: "<REPLACE_ME>"
            - name: AMAZON_AWS_SECRETKEY
              value: "<REPLACE_ME>"
            - name: AMAZON_AWS_REGION
              value: "<REPLACE_ME>"
            - name: AMAZON_AWS_BUCKETPUBLIC
              value: "<REPLACE_ME>"
            - name: AMAZON_AWS_BUCKETPRIVATE
              value: "<REPLACE_ME>"
            - name: CLOUDFRONT_KEYPAIRID
              value: "<REPLACE_ME>"
            - name: CLOUDFRONT_PRIVATEKEYTEXT
              value: "<REPLACE_ME>"
            - name: CUSTOM_DEV_SECRET
              value: "<REPLACE_ME>"
            - name: CUSTOM_TOKEN_PRIVATE_KEY
              value: "<REPLACE_ME>"
          resources:
            requests:
              cpu: 500m
              memory: 1Gi
            limits:
              cpu: 1000m
              memory: 2Gi
          startupProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 10
            failureThreshold: 18
            timeoutSeconds: 5
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 30
            timeoutSeconds: 5
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 3
---
apiVersion: v1
kind: Service
metadata:
  name: internhasha
  namespace: <NAMESPACE>
spec:
  type: ClusterIP
  selector:
    app: internhasha
  ports:
    - port: 80
      targetPort: 8080
---
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: internhasha
  namespace: <NAMESPACE>
spec:
  gateways:
    - <NAMESPACE>/istio-gateway
    - mesh
  hosts:
    - internhasha-api.wafflestudio.com
  http:
    - route:
        - destination:
            host: internhasha
---
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: internhasha-secrets
  namespace: <NAMESPACE>
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secretsmanager
    kind: ClusterSecretStore
  target:
    name: internhasha-secrets
  dataFrom:
    - extract:
        key: internhasha/prod/<SECRET_NAME>
```