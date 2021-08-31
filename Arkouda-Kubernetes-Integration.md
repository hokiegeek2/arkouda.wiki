# Arkouda-Kubernetes Integration

The [external-systems](https://github.com/hokiegeek2/arkouda/tree/external-systems) branch includes work geared towards integrating a bare-metal or slurm Arkouda cluster with service discovery environments such as Kubernetes or Consul. Specifically, Arkouda is deployed either "bare-metal" by using the GASNET S (SSH) Spawner over UDP or via Slurm. An external service endpoint is then created within Kubernetes, Consul, etc... to enable applications deployed in those environments to leverage service discovery in connecting to Arkouda.

# Kubernetes Integration

## Arkouda as an External Service

Integrating Arkouda on bare-metal or Slurm with Kubernetes applications such as jupyterlab consists of creating a Kubernetes Service and a corresponding Endpoint. For some use cases, updating the Endpoint is a required step to confirm the connect host or ip address is correct. For example, the locale 0 host--and therefore the connect host--ip address is not known until the arkouda-server and all arkouda-locale processes start up for Arkouda-on-k8s as well as Arkouda-on-slurm deployments where UDP is the comm-substrate. 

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

### Required Environment Variables for Registering with Kubernetes

Registering Arkouda with Kubernetes involves creating a Service and Endpoint. The required environment variables are as follows:

```
K8S_HOST=https://localhost:8443
NAMESPACE=arkouda-namespace
EXTERNAL_SERVICE_NAME=arkouda-service-name
EXTERNAL_SERVICE_PORT=arkouda-port
EXTERNAL_SERVICE_TARGET_PORT=arkouda-port-by-default
ENDPOINT_NAME=arkouda-service-name
ENDPOINT_PORT=arkouda-port

# Required HTTPS params
export KEY_FILE=path-to-key-file
export CERT_FILE=path-to-crt-file
export CACERT_FILE=path-to-kubernetes-ca.pem-file

# Set if the key has a password
export KEY_PASSWD=password
```

### Slurm sbatch File for Arkouda Deployments

```
#!/bin/bash
#
#SBATCH --job-name=arkouda-3-node
#SBATCH --output=/tmp/arkouda.out
#SBATCH --mem=4096
#SBATCH --ntasks=3
#SBATCH --uid=1000
#SBATCH --nodes=3
 
export CHPL_COMM_SUBSTRATE=udp
export GASNET_MASTERIP=''
export SSH_SERVERS=''
export GASNET_SPAWNFN=S

export NAMESPACE=arkouda
export ENDPOINT_NAME=arkouda
export ENDPOINT_PORT=5555
export K8S_HOST=https://localhost:6443
export EXTERNAL_SERVICE_NAME=arkouda
export EXTERNAL_SERVICE_PORT=5555
export EXTERNAL_SERVICE_TARGET_PORT=5555
export KEY_FILE=tls.key
export CERT_FILE=tls.crt
export CACERT_FILE=/etc/kubernetes/ssl/kube-ca.pem

/tmp/arkouda_server -nl 3
```