# Integrating External Arkouda Cluster with Kubernetes

The [external-systems](https://github.com/hokiegeek2/arkouda/tree/external-systems) branch includes work geared towards integrating a bare-metal or slurm Arkouda cluster with service discovery environments such as Kubernetes or Consul.

## Kubernetes Integration

### Kubernetes Service for Access to External Services

Integrating Arkouda on bare-metal or Slurm with Kubernetes-hosted applications such as jupyterlab consists of creating a Kubernetes Service and a corresponding Endpoints to enable access from within Kubernetes. As described [here](https://kubernetes.io/docs/concepts/services-networking/service/#services-without-selectors), this process involves creating a Kubernetes service without a selector, or pointer to a Kubernetes deployment. Instead, the k8s Service is mapped to an Endpoints record as shown below:

```
apiVersion: v1
kind: Service
metadata:
  name: arkouda
spec:
  ports:
    - protocol: TCP
      port: 5555
      targetPort: 5555

----------------------------------------

apiVersion: v1
kind: Endpoints
metadata:
  name: arkouda
subsets:
  - addresses:
      - ip: 
    ports:
      - port: 5555
```

### Arkouda ExternalSystem Module: Leveraging Chapel Curl to Register with Kubernetes 

The [external-systems](https://github.com/hokiegeek2/arkouda/tree/external-systems) branch has the [ExternalSystem](https://github.com/hokiegeek2/arkouda/blob/external-systems/src/ExternalSystem.chpl) module that contains procedures that register as well as deregister Arkouda with Kubernetes. Specifically, the [registerWithKubernetes](https://github.com/hokiegeek2/arkouda/blob/59bb060c6897db3edb905475f1d25fcea34c9304/src/ExternalSystem.chpl#L311) procedure creates a Kubernetes Service and Endpoint that enable service discovery of external services such as Arkouda-on-slurm from within Kubernetes. Conversely, the [deregisterFromKubernetes](https://github.com/hokiegeek2/arkouda/blob/59bb060c6897db3edb905475f1d25fcea34c9304/src/ExternalSystem.chpl#L383) procedure deletes the Kubernetes Service and Endpoint upon Arkouda server shutdown. Important note: the Arkouda server must be shut down via the arkouda client shutdown command; otherwise, the Arkouda k8s Service and Endpoints will be orphaned.

Building Arkouda with Curl enabled requires the libcurl4-openssl-dev lib on Ubuntu. Note: not sure what is required for CentOS.

```
sudo apt-get install libcurl4-openssl-dev
```

### Required Files for Registering with Kubernetes

The Chapel Curl logic must use HTTPS to register with Kubernetes via the Kubernetes Rest API. Accordingly, SSL .crt and .key files signed with the Kubernetes certificate authority (CA) file must be deployed to all bare-metal/Slurm nodes along with the Kubernetes CA file. 

An example of generating the required files is as follows:

```
# Generate base key file
openssl genrsa -out arkouda.key 2048

# User and password generated in this step
openssl req -new -key arkouda.key -out arkouda.csr

# sign with k8s CA
sudo openssl x509 -req -in arkouda.csr -CA /etc/kubernetes/ssl/kube-ca.pem -CAkey /etc/kubernetes/ssl/kube-ca-key.pem -CAcreateserial -out arkouda.crt -days 730

```

### Creating the Kubernetes User with arkouda.crt and arkouda.key Files

```
kubectl config set-credentials arkouda --client-certificate=arkouda.crt --client-key=arkouda.key
```

### Setting ClusterRoleBinding to Authorize read/write Access to Kubernetes Client API

With the k8s secret composed of the arkouda.key and arkouda.crt in place, create the ClusterRoleBinding needed to authorize the Arkouda user read/write access to the Kubernetes Client API.

```
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: arkouda-rbac
subjects:
- kind: User
  name: arkouda
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole #this must be Role or ClusterRole
  name: cluster-admin # must match the name of the Role
  apiGroup: rbac.authorization.k8s.io
```

```
kubectl apply -f arkouda-rbac.yaml
```

### Required Environment Variables for Registering with Kubernetes

Registering Arkouda with Kubernetes involves creating a Service and Endpoint. The required environment variables for the Slurm job or the bare-metal GASNET S Spawner deployment are as follows:

```
K8S_HOST=https://localhost:8443
NAMESPACE=arkouda-namespace
EXTERNAL_SERVICE_NAME=arkouda-service-name
EXTERNAL_SERVICE_PORT=arkouda-port
EXTERNAL_SERVICE_TARGET_PORT=arkouda-port-by-default
ENDPOINT_NAME=arkouda-service-name
ENDPOINT_PORT=arkouda-port

# Required HTTPS params
export KEY_FILE=path-to-key-file-on-slurm-hosts
export CERT_FILE=path-to-crt-file-on-slurm-hosts
export CACERT_FILE=path-to-kubernetes-ca.pem-file-on-slurm-hosts

# Set if the key has a password
export KEY_PASSWD=password
```

### Slurm sbatch File for Arkouda Deployments

An example slurm batch file with the required env variable is shown below.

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
export K8S_HOST=https://localhost:6443 #result from kubectl cluster-info command
export EXTERNAL_SERVICE_NAME=arkouda
export EXTERNAL_SERVICE_PORT=5555
export EXTERNAL_SERVICE_TARGET_PORT=5555
export KEY_FILE=/opt/arkouda/tls.key #on slurm hosts
export CERT_FILE=/opt/arkouda/tls.crt #on slurm hosts
export CACERT_FILE=/etc/kubernetes/ssl/kube-ca.pem #on slurm hosts

/opt/arkouda/arkouda_server -nl 3 --arkouda_server.externalSystem=SystemType.KUBERNETES
```