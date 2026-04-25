# Kubernetes Manifest - internhasha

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
          image: <ACCOUNT_ID>.dkr.ecr.ap-northeast-2.amazonaws.com/internhasha-prod/server:latest
          ports:
            - containerPort: 8080
          env:
            # Spring Datasource
            - name: SPRING_DATASOURCE_URL
              valueFrom:
                secretKeyRef:
                  name: internhasha-secrets
                  key: SPRING_DATASOURCE_URL
            - name: SPRING_DATASOURCE_USERNAME
              valueFrom:
                secretKeyRef:
                  name: internhasha-secrets
                  key: SPRING_DATASOURCE_USERNAME
            - name: SPRING_DATASOURCE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: internhasha-secrets
                  key: SPRING_DATASOURCE_PASSWORD
            # Redis
            - name: SPRING_DATA_REDIS_HOST
              valueFrom:
                secretKeyRef:
                  name: internhasha-secrets
                  key: SPRING_DATA_REDIS_HOST
            - name: SPRING_DATA_REDIS_PORT
              value: "6379"
            - name: SPRING_DATA_REDIS_DATABASE
              value: "4"
            # Mail
            - name: SPRING_MAIL_USERNAME
              valueFrom:
                secretKeyRef:
                  name: internhasha-secrets
                  key: SPRING_MAIL_USERNAME
            - name: SPRING_MAIL_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: internhasha-secrets
                  key: SPRING_MAIL_PASSWORD
            # AWS Configuration (non-sensitive)
            - name: AMAZON_AWS_REGION
              value: "ap-northeast-2"
            # AWS S3 Buckets (sensitive)
            - name: AMAZON_AWS_BUCKETPUBLIC
              valueFrom:
                secretKeyRef:
                  name: internhasha-secrets
                  key: AMAZON_AWS_BUCKETPUBLIC
            - name: AMAZON_AWS_BUCKETPRIVATE
              valueFrom:
                secretKeyRef:
                  name: internhasha-secrets
                  key: AMAZON_AWS_BUCKETPRIVATE
            # CloudFront
            - name: CLOUDFRONT_KEYPAIRID
              valueFrom:
                secretKeyRef:
                  name: internhasha-secrets
                  key: CLOUDFRONT_KEYPAIRID
            - name: CLOUDFRONT_PRIVATEKEYTEXT
              valueFrom:
                secretKeyRef:
                  name: internhasha-secrets
                  key: CLOUDFRONT_PRIVATEKEYTEXT
            # Custom tokens and secrets
            - name: CUSTOM_DEV_SECRET
              valueFrom:
                secretKeyRef:
                  name: internhasha-secrets
                  key: CUSTOM_DEV_SECRET
            - name: CUSTOM_TOKEN_PRIVATE_KEY
              valueFrom:
                secretKeyRef:
                  name: internhasha-secrets
                  key: CUSTOM_TOKEN_PRIVATE_KEY
            # Domain configuration (non-sensitive)
            - name: CUSTOM_DOMAIN_NAME
              value: "internhasha-api.wafflestudio.com"
            - name: CUSTOM_PROTOCOL
              value: "https"
            - name: CUSTOM_IS_SECURE
              value: "true"
            # Redis auth prefix
            - name: AUTH_REDIS_PREFIX
              value: "internhasha:prod"
          resources:
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              cpu: 500m
              memory: 1Gi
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
        key: internhasha/prod/server
```