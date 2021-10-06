# Arkouda-on-Kubernetes Deployment Summary

The Kubernetes deployment of Arkouda involves the following:

1. Packaging the Arkouda Python client within a tar.gz file
2. Building the Arkouda Docker images
3. Helm install the arkouda-locale to deploy the locale containers
4. Helm install arkouda-server Helm to deploy the arkouda_server

## Packaging the Arkouda Python client within a tar.gz file

Within the Arkouda project root directory, execute the following command, which builds a tar.gz Arkouda client distribution:

```
python3 -m build
```
With the tar.gz file built, execute the following command to determine the name of the folder within the tar file containing the Python distribution:

```
tar --exclude="*/*" -tf dist/arkouda*
arkouda-2021.8.20+151.g9a55747/
```

With the name of the Python distribution folder in hand, set the ARKOUDA_DIST_FOLDER env variable:

```
export ARKOUDA_DIST_FOLDER=arkouda-2021.8.20+151.g9a55747
```

Finally, move the .tar.gz file to the Arkouda project root folder as follows:

```
mv dist/arkouda-2021.8.20+149.gc064829.dirty.tar.gz arkouda.tar.gz
```

## Building the Arkouda Docker images

There are two Arkouda Docker images: udp-arkouda-server-base and the udp-arkouda-server. The udp-arkouda-server-base image contains the desired Chapel version and corresponding dependencies while the udp-arkouda-server image adds the Arkouda build suitable for deployment on Kubernetes.

```
export VERSION=0.2.0
export CHPL_VERSION=1.25.0

docker build --build-arg CHPL_VERSION=$CHPL_VERSION -f udp-arkouda-server-base \
                  -t hokiegeek2/udp-arkouda-server-base:$VERSION .
docker build --build-arg ARKOUDA_DIST_FOLDER=arkouda-2021.8.20+149.gc064829.dirty \
                  -f udp-dynamic-arkouda-server -t hokiegeek2/udp-arkouda-server:$VERSION .
```

## Helm install the arkouda-locale to deploy the locale containers

The arkouda-locale Helm install deploys the Arkouda containers that host the Chapel locales when the arkouda_server process is started. The  arkouda-locale Helm chart is located within the $ARKOUDA_HOME/multilocale-dynamic-arkouda-locale-chart directory.

The  Helm install command is as follows:

```
helm install -n arkouda arkouda-locale multilocale-dynamic-arkouda-locale-chart/
```

## Helm install arkouda-server Helm to deploy the arkouda_server (locale 0) and locale 1..n instances

The arkouda-server Helm deployment starts the arkouda_server process which in turns starts up Arkouda Chapel locales on the arkouda-locale containers. The  arkouda-server Helm chart is located within the $ARKOUDA_HOME/multilocale-dynamic-arkouda-server-chart directory.

The  Helm install command is as follows:

```
helm install -n arkouda arkouda-server multilocale-dynamic-arkouda-server-chart/
```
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
