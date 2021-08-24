# Arkouda-Kubernetes Integration

The [external-systems](https://github.com/hokiegeek2/arkouda/tree/external-systems) branch includes work geared towards integrating a bare-metal or slurm Arkouda cluster with service discovery environments such as Kubernetes or Consul.

## Kubernetes Integration

Integrating Arkouda on bare-metal or Slurm with Kubernetes applications consists of creating a Kubernetes Service and a corresponding Endpoint.

### Required Environment Variables

The following env variables are required to configure the k8s service once the Arkouda cluster starts up.
```
HTTP_URL=https://localhost:8443/api/v1/namespaces/$NAMESPACE/endpoints/$APP_NAME
HTTP_PAYLOAD=[{"op": "replace", "path": "/subsets", "value": [{"addresses": [{"ip": "%s"}]}]}]
NAMESPACE=arkouda
APP_NAME=arkouda
KEY_FILE=/Users/hokiegeek2/development/tla.key
CERT_FILE=/Users/hokiegeek2/development/tls.crt
CACERT_FILE=/Users/hokiegeek2/.minikube/CA.crt
```