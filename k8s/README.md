# k8s/ — Manifiestos de Kubernetes (IE2)

Manifiestos versionados del microservicio `usuarios-svc`. Los aplica **solo el pipeline**
(job `deploy-eks`), nunca a mano.

| Archivo | Qué crea |
|---|---|
| `namespace.yaml` | Namespace `caso10` |
| `deployment.yaml` | Deployment `usuarios-svc` (probes, recursos, anotaciones de scraping) |
| `service.yaml` | Service ClusterIP `usuarios-svc:8080` |
| `hpa.yaml` | Autoescalado por CPU (requiere metrics-server) |

La imagen se inyecta en el pipeline con `envsubst` (variable `${IMAGE}`).
