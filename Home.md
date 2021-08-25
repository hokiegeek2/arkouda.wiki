# Arkouda-Kubernetes Integration

The [external-systems](https://github.com/hokiegeek2/arkouda/tree/external-systems) branch includes work geared towards integrating a bare-metal or slurm Arkouda cluster with service discovery environments such as Kubernetes or Consul.

## Kubernetes Integration

Integrating Arkouda on bare-metal or Slurm with Kubernetes applications consists of creating a Kubernetes Service and a corresponding Endpoint.

### Required Environment Variables

The following env variables are required to configure the k8s service once the Arkouda cluster starts up.
```
# Arkouda service and endpoint configuration
export NAMESPACE=arkouda
export APP_NAME=arkouda
export HTTP_URL=https://localhost:8443/api/v1/namespaces/$NAMESPACE/endpoints/$APP_NAME
export HTTP_PAYLOAD=[{"op": "replace", "path": "/subsets", "value": [{"addresses": [{"ip": "%s"}],"ports": [{"port":%i,"protocol":"TCP"}]}]}]

# Required HTTPS params
export KEY_FILE=/Users/hokiegeek2/development/tls.key
export CERT_FILE=/Users/hokiegeek2/development/tls.crt
export CACERT_FILE=/Users/hokiegeek2/.minikube/CA.crt

# Set if the key has a password
export KEY_PASSWD=password
```