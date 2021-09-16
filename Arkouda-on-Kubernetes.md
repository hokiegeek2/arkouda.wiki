
### Required Environment Variables for Kubernetes Endpoint Patch

The following env variables are required to patch the k8s Endpoint once the Arkouda cluster starts up. 
```
# Arkouda service and endpoint configuration
export NAMESPACE=arkouda
export APP_NAME=arkouda
export HTTP_URL=https://localhost:8443/api/v1/namespaces/$NAMESPACE/endpoints/$APP_NAME
export HTTP_PAYLOAD=[{"op": "replace", "path": "/subsets", "value": [{"addresses": [{"ip": "%s"}],"ports": [{"port":%i,"protocol":"TCP"}]}]}]

# Required HTTPS params
export KEY_FILE=path-to-key-file
export CERT_FILE=path-to-crt-file
export CACERT_FILE=path-to-kubernetes-ca.pem-file

# Set if the key has a password
export KEY_PASSWD=password
```
