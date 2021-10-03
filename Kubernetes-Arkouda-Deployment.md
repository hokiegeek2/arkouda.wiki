## Summary

Investigate the possibility of deploying Arkouda within a cloud environment, roughly defined as follows:

1. Packaging of applications within containers, starting with Docker images
2. Deployment on Kubernetes w/ all containers and pods exclusively using the Kubernetes scheduler 
3. Support for multi-locale deployments either via 2..n dockers or a custom Kubernetes operator
4. Networking via GASNet over infiniband

All artifacts from this study in the [arkouda-cloud](https://github.com/hokiegeek2/arkouda/tree/arkouda-cloud) branch within my [Arkouda fork](https://github.com/hokiegeek2/arkouda)

## Kubernetes Deployment

Deploying Arkouda within a Kubernetes/Docker-based environment ideally will feature the multi-locale Arkouda server deployed as a StatefulSet or ReplicaSet of 1..n pods and a pip install of the Arkouda client in a Jupyter notebook environment like Jupyterhub. 

At a minimum, will need to have the arkouda_server process deployable via a Docker container orchestrated by Kubernetes.

### Single-Host Arkouda Containerization

The Arkouda [server docker image](https://github.com/hokiegeek2/arkouda/blob/arkouda-cloud/arkouda-server-docker) extends the Chapel [GASNet smp](https://hub.docker.com/r/chapel/chapel-gasnet/) image for prototyping purposes. 

#### Special Chapel Build Procedure for Chapel on K8s

An important detail within the Dockerfile is the following:

```
RUN export CHPL_GASNET_MORE_CFG_OPTIONS=--enable-force-posix-realtime
WORKDIR $CHPL_HOME
RUN touch third-party/gasnet/Makefile
RUN make -j
```
Without this set of entries a timing precision error was thrown by the Arkouda server upon deployment as a Docker container to Kubernetes.

The Arkouda server docker build command is as follows;

```
docker build -f arkouda-server-docker -t hokiegeek2/arkouda-server:0.0.1
```

The Arkouda server docker image for single-locale Arkouda-on-k8s is located [here](https://hub.docker.com/repository/docker/hokiegeek2/arkouda-server).

### Single-Host Arkouda Server Kubernetes Deployment: Helm Chart

The single-host Arkouda Server is deployed as a Docker container on Kubernetes via a [Helm Chart](https://github.com/hokiegeek2/arkouda/tree/arkouda-cloud/arkouda-server-chart). The [values.yaml](https://github.com/hokiegeek2/arkouda/blob/arkouda-cloud/arkouda-server-chart/values.yaml) file encapsulates cluster-specific config parameters:

```
######################## Pod Settings ########################

releaseVersion: 0.0.5
imagePullPolicy: IfNotPresent
numServers: 1

################ Arkouda Server Configuration ################

server: 
  host: 0.0.0.0
  port: 5555
  numLocales: 1
  authenticate: false
  verbose: false
  memTrack: true
  resources:
    limits:
      cpu: 500m
      memory: 512Mi
    requests:
      cpu: 250m
      memory: 256Mi

```

An example Helm install command from the Arkouda project root directory is as follows:

```
helm install -n arkouda arkouda-server arkouda-server-chart/
```

In this example, the Arkouda server is deployed to the arkouda namespace.

### Arkouda Client Kubernetes Deployment: Docker or pip Install

The Arkouda client can be deployed on Kubernetes as a [Docker container](https://github.com/hokiegeek2/arkouda/blob/arkouda-cloud/arkouda-client-docker) as part of another deployment or via a pip install within a Jupyter notebook environment such as [Jupyterhub](https://jupyter.org/hub).

### Initial Deployment of Arkouda on Kubernetes

The initial Arkouda Kubernetes deployment consisted of a single locale Arkouda server Docker deployment coupled with a pip install of the Arkouda client within a Dask Jupyterhub deployment.

![](https://user-images.githubusercontent.com/10785153/116131275-2f14d180-a69a-11eb-9ee9-17c70ae75aeb.png)

![](https://user-images.githubusercontent.com/10785153/116131317-3e941a80-a69a-11eb-9a7e-18d0fcd3db42.png)

While single-locale Arkouda-on-k8s provides a proof-of-concept of deploying Arkouda on Kubernetes, a key issue is that this represents a single locale Arkouda deployment and therefore does not leverage the horizontal scalability built into Arkouda via it's Chapel foundation. Consequently, an alternative Docker image is needed that enables multi-locale deployments. Ideally, a dockerized, multi-locale Arkouda would utilize the Kubernetes scheduler--either wholly or in part--so that the entire Arkouda client-server stack can be deployed on Kubernetes.

## Multi-locale Arkouda on Kubernetes: The Requirements

In order to deploy multi-locale Arkouda on Kubernetes, the following tech elements are required:

1. Multi-locale, multi-host Docker--an image that enables launching of Arkouda across multiple locales deployed on multiple hosts.
2. Non-smp COMM_SUBSTRATE--A GASNET comm substrate is needed that enable locale-locale comms across locales deployed on multiple hosts. At a minimum, the COMM_SUBSTRATE cannot be smp, which is the substrate where locales communicate across shared memory on one machine.
3. Helm install of the arkouda_server master --a Helm chart for deploying the Arkouda docker with the arkouda_server master in multi-locale mode

In addition, it would be preferable to schedule multi-host, multi-locale Arkouda via Kubernetes for the arkouda_server-locale0 process _as well as all remaining locales_ to leverage the Kubernetes metrics, monitoring, and lifecycle management capabilities for the _entire_ Arkouda server runtime. 

### Multi-locale, Multi-host Arkouda Docker Image

As detailed above, the initial Arkouda Kubernetes deployment features a [docker image](https://github.com/hokiegeek2/arkouda/blob/arkouda-cloud/arkouda-server-docker) that extends the Chapel gasnet smp [image](https://github.com/chapel-lang/chapel/blob/release/1.24/util/dockerfiles/gasnet-smp/Dockerfile). Since this image uses the smp [COMM_SUBSTRATE](https://chapel-lang.org/docs/usingchapel/multilocale.html), it simply simulates a multi-locale, multi-host Arkouda deployment on a single host. 

A Docker image that enables a multi-locale, multi-host configurations ideally will support an Arkouda Kubernetes deployment where all locales are deployed within Docker containers. Consequently, the GASNET configuration for such an image would specify the following:

1. platform-agnostic COMM_SUBSTRATE
2. technology-agnostic, remoteable spawner that integrates with the Kubernetes scheduler

### Alternative Scheduler

[Slurm](https://slurm.schedmd.com/documentation.html) is normally the choice to schedule locales in multi-locale Arkouda deployments where there's one locale per host. Replacing Slurm with Kubernetes to schedule a multi-local Arkouda cluster would enable a single orchestrator/scheduler for HPC as well as microservice workflows. 

One possibility would be to launch a job in Kubernetes which uses the [GASNET S spawner over udp](https://gasnet.lbl.gov/dist-ex/udp-conduit/README) to launch the locales. In such a scenario, a helper application would be needed to register the servers and corresponding compute resources to prevent any host from being saturated.

### Initial Approach to Non-Slurm, Multilocale Arkouda

To simplify the problem space, a bare-metal multi-locale, multi-host, non-slurm deployment was studied. A combination of the [udp COMM_SUBSTRATE](https://chapel-lang.org/docs/platforms/udp.html#using-udp) and SSH GASNET_SPAWNFN was studied given that (1) udp is platform-agnostic (2) udp enables a non-Slurm launcher (amudprun) and (3) the generic SSH spawner can be used. 

Building Arkouda to enable udp-amudprun-ssh, baremetal deployment is as follows:
```
tar xvf chapel-1.23.0.tar.gz 
cd chapel-1.23.0/

source util/quickstart/setchplenv.bash
export CHPL_COMM_SUBSTRATE=udp
export CHPL_COMM=gasnet
export CHPL_LAUNCHER=amudprun #this is actually the default for udp
export GASNET_SPAWNFN=S
export SSH_SERVERS=‘space-delimited list of hostnames/ip addresses’

make
```
The next step is to scp the resulting arkouda_server and arkouda_server_real files to all hosts specified in SSH_SERVERS. In addition, password-less SSH via certificates for all hosts must be configured to enable communication between the locales. 

The runtime env variables on the Arkouda launch node are as follows:
```
GASNET_MASTERIP=<host where Arkouda is launched from>
GASNET_SPAWNFN=S
SSH_SERVERS=<space-delimited list of hosts Arkouda is to be deployed to>
```

Arkouda is launched in the standard way:
```
./arkouda_server -nl <desired number of locales>
```

Arkouda client view:
![](https://user-images.githubusercontent.com/10785153/119047149-8c472e80-b98b-11eb-8fed-6264af66af43.png)

Arkouda server view:
![](https://user-images.githubusercontent.com/10785153/119047777-58b8d400-b98c-11eb-9027-e0994b7e46c0.png)

### Multi-Locale, Multi-Host Arkouda Docker

The multi-locale, non-slurm [Dockerfile](https://github.com/hokiegeek2/arkouda/blob/arkouda-cloud/no-slurm-arkouda-server-docker) is modeled after the Chapel base [Dockerfile](https://github.com/chapel-lang/chapel/blob/release/1.24/util/dockerfiles/gasnet-smp/Dockerfile), but does not extend it due some customization required to launch a non-Slurm configuration of Arkouda that uses a combination of the [udp](https://chapel-lang.org/docs/platforms/udp.html#using-udp) [CHPL_COMM_SUBSTRATE](https://chapel-lang.org/docs/usingchapel/multilocale.html#set-comm-conduit), amudprun CHPL_LAUNCHER, and S GASNET_SPAWNFN spawner. Specifically, the GASNET_MASTERIP and the master SSH_SERVERS hostname must be passed into the image build configuration to enable the check-zmq make target with Chapel compiled with the udp CHPL_COMM_SUBSTRATE.

Consequently, the docker image is built as follows:
```
docker build -f no-slurm-arkouda-server --build-arg GASNET_MASTERIP='<master/launch host>' --build-arg SSH_SERVERS='<master/launch host' --network host -t hokiegeek2/arkouda-server-no-slurm:0.0.5 .
```

The corresponding container is started as follows:
```
docker run -it --rm --network host hokiegeek2/arkouda-server-no-slurm:0.0.5
```
The arkouda_server-locale0 process is started in the Docker container:

![](https://user-images.githubusercontent.com/10785153/119345936-8a20f080-bc67-11eb-923f-6c8f81ab843d.png)

Locales 1..n are started as bare-metal Chapel processes:

![](https://user-images.githubusercontent.com/10785153/119346513-4c709780-bc68-11eb-81ab-6806bdf08f9e.png)

Running docker in host networking mode is required for arkouda_server-locale0 process to launch locales 1..n in a native, bare-metal manner. Launching locales 1..n as Docker containers via custom GASNET spawner is currently being studied as of 20210525.

## Multi-Locale Arkouda on Kubernetes: Initial Approach

The initial version of multi-locale, udp Arkouda on Kubernetes uses a [Helm chart](https://github.com/hokiegeek2/arkouda/tree/arkouda-cloud/multilocale-arkouda-server-chart) that deploys the arkouda_server-locale0 process within the [Docker container](https://github.com/hokiegeek2/arkouda/blob/arkouda-cloud/no-slurm-arkouda-server-docker) discussed above. Also as discussed above, locales 1..n are launched as native Chapel processes via a combination of the udp CHPL_COMM_SUBSTRATE, amudprun CHPL_LAUNCHER, and S GASNET_SPAWNFN spawner:

![](https://user-images.githubusercontent.com/10785153/119384315-8191df80-bc92-11eb-8a14-b1f405137b3c.png)

![](https://user-images.githubusercontent.com/10785153/119384380-9f5f4480-bc92-11eb-9e96-3fdbed548f3d.png)

The helm chart is deployed as follows:
```
helm install arkouda -n arkouda multilocale-arkouda-server-chart/
```

Consequently, this initial approach fulfills the following requirements:

1. Deploy multi-locale Arkouda in non-smp mode on Kubernetes where there is one Arkouda locale per physical box
2. Schedule dockerized arkouda_server-locale0 with Kubernetes
3. Utilize the udp CHPL_COMM_SUBSTRATE, amudprun launcher, and SSH spawner to obviate the need for the Slurm scheduler

As detailed above, requirement (3) is satisfied by a combination of (1) scheduling arkouda_server-locale0 via Kubernetes and (2) utilizing the udp CHPL_COMM_SUBSTRATE, amudprun launcher, and SSH spawner to launch locales 1..n. Consequently, the Arkouda cluster is scheduled, in part, by Kubernetes via an arkouda_server-locale0 pod. Importantly, while this approach enables deployment of Arkouda on Kubernetes, locales1..n (1) are not launched in Docker containers and (2) are not scheduled by Kubernetes. Accordingly, the initial approach to multilocale Arkouda on Kubernetes is a hybrid solution of k8s orchestration of arkouda_server-locale0 combined with native deployment of locale1..n Chapel processes that represents the possibility of deploying Arkouda in pure Kubernetes environments.

A very important detail of the initial k8s approach is that, analogous to the Docker-bare metal deployment discussed above, the initial Arkouda on k8s plan requires the arkouda_server-locale0 pod to be deployed in host networking mode. Alternatives that would obviate the need for host networking are currently being studied as of 20210525.

## Revised k8s Deployment Approach: Fulfill Remaining Requirements

A revised approach was studied that would do the following:

1. Deploy all Arkouda locales in Docker containers
2. Schedule all Arkouda locales with Kubernetes
3. Deploy in all Arkouda containers in the Kubernetes control plane

To enable the arkouda_server process to launch locales 1..n in Docker containers, two possibilities were investigated: (1) the GASNET [CSPAWN_CMD](https://gasnet.lbl.gov/dist-ex/udp-conduit/README) custom spawner and (2) pre-launching locales 1..n. 

### Launching Arkouda locales 1..n via GASNET C spawner

The GASNET C spawner approach involves launching locales 1..n from within the arkouda_server-locale0 pod using the following GASNET env variables:

```
export GASNET_MASTERIP='arkouda_server-locale0 pod IP address'
export GASNET_SPAWNFN=C
export CSPAWN_SERVERS='space-delimited list of locale 1..n host or pod ip addresses'
export GASNET_CSPAWN_CMD='docker run command'
```

The main problem with this approach is that the arkouda_server-locale0 pod launches the locale 1..n dockers as opposed to Kubernetes.

### Launching Arkouda locales 1..n via pre-allocated locale pods

This approach leverages the k8s scheduler and Docker containers to launch and manage the lifecycles of two sets of Arkouda pods: arkouda_server-locale0 and locale1..n. Consequently, this approach, if successful will utilize Kubernetes to schedule, as well as control the resources allocated for, all Arkouda locales. In addition, since this approach would utilize locale1..n pods, the supplied IP addresses will be within the Kubernetes control plane and therefore all Arkouda locales will be accessible within Kubernetes for monitoring, metrics, and alerting purposes.

The pre-allocated locales approach involves the following steps:

1. Deploy via Helm arkouda-locale pods that will host Arkouda locales 1..n
2. Deploy via Helm the arkouda-server pod containing the arkouda_server-locale0 process
3. Within the arkouda-server pod discover the arkouda-locale pod IP addresses via the k8s API
4. Generate the SSH_SERVERS, GASNET_MASTERIP, and NUMLOCALES env variables within the arkouda-server pod
5. Launch arkouda_server-local0 in the arkouda-server pod
6. Launch locales 1..n in the arkouda-locale pods

### Proof-of-Concept via Manual Configuration

To test out whether an approach leveraging a stepwise deployment of arkouda-locale pods followed by an arkouda-server pod deployment is viable, two Helm charts were developed:

1. [arkouda-server](https://github.com/hokiegeek2/arkouda/tree/arkouda-cloud/multilocale-dynamic-arkouda-server-chart) configures the deployment of a pod containing the arkouda_server-locale0 process
2. [arkouda-locale](https://github.com/hokiegeek2/arkouda/tree/arkouda-cloud/multilocale-dynamic-arkouda-locale-chart) configures 1..n pods each containing an environment for launching one of the Arkouda locales 1..n

The arkouda-server Helm chart leverages the arkouda-server the [Docker image](https://github.com/hokiegeek2/arkouda/blob/arkouda-cloud/udp-dynamic-arkouda-server) that has the following:

1. Chapel configured for the udp via NV CHPL_COMM_SUBSTRATE=udp, CHPL_COMM=gasnet, CHPL_LAUNCHER=amudprun
2. Arkouda installation including arkouda_server and arkouda_server_real needed to start arkouda_server in multi-locale mode
3. openssh server for using the GASNET S (SSH) spawner
4. start-arkouda-server.sh script used to launch the openssh server and then arkouda_server with the configured number of locales

Initial testing used this image for both the arkouda-server and arkouda-locale Helm charts, but a separate Docker image was developed for [arkouda-locale](https://github.com/hokiegeek2/arkouda/blob/arkouda-cloud/udp-dynamic-arkouda-locale).

The docker builds are as follows:
```
# base image covers the Chapel portion 
docker build --build-arg CHPL_VERSION=1.24.0 -f udp-arkouda-server-base -t hokiegeek2/udp-arkouda-server-base:$VERSION .

docker build --network host --build-arg CHPL_VERSION='1.24.0' --build-arg SSH_SERVERS='0.0.0.0' --build-arg GASNET_MASTERIP='0.0.0.0' -f udp-dynamic-arkouda-server -t hokiegeek2/udp-dynamic-arkouda-server:$VERSION .
```

The process starts with the Helm installation of 1..n arkouda-locales and arkouda-server:
```
helm install -n arkouda arkouda-locale multilocale-dynamic-arkouda-locale-chart/
helm install -n arkouda arkouda-server multilocale-dynamic-arkouda-server-chart/
```

The kubectl command is used to confirm successful deployment of the arkouda-locale and arkouda-server pods:

![](https://user-images.githubusercontent.com/10785153/120641673-df1bee00-c441-11eb-90b2-f335a2b7d208.png)

Using the kubectl command to shell into the arkouda-locale pod, retrieve the pod ip address:
![](https://user-images.githubusercontent.com/10785153/120642207-9add1d80-c442-11eb-8004-713b62f88784.png)

In addition, start the arkouda-locale ssh server to enable launching the arkouda-locale arkouda_server process

Similarly, shell into the arkouda-server pod via kubectl to retrieve that pod's ip address. With the IP addresses corresponding to the arkouda-server and 1...n arkouda-locale pods, configure GASNET_MASTERIP (arkouda-server IP address), SSH_SERVERS (arkouda-server and arkouda-locale pod IP addresses), and NUMLOCALES (total number of arkouda pods):

![](https://user-images.githubusercontent.com/10785153/120642883-7170c180-c443-11eb-9755-53581b715406.png)

Execute the start-arkouda-server.sh shell script and confirm all locales started up correctly:

![](https://user-images.githubusercontent.com/10785153/120643074-b3016c80-c443-11eb-9fbc-c9b9b166d170.png)

The Arkouda python client view shows both configured locales started up correctly within Kubernetes:

![](https://user-images.githubusercontent.com/10785153/120643609-61a5ad00-c444-11eb-9bbf-d54d78c01cb2.png)

Again shelling into the arkouda-locale and arkouda-server pods, respectively, shows that each pod contains an arkouda process:

arkouda-server:

![](https://user-images.githubusercontent.com/10785153/120661632-7428e200-c456-11eb-857f-e1aae773fb05.png)

arkouda-locale:

![](https://user-images.githubusercontent.com/10785153/120546376-c669f480-c3bd-11eb-894b-3855600c9075.png)

## Next Steps for Pure Kubernetes Arkouda Deployment

The proof-of-concept detailed above demonstrates that a pure Kubernetes Arkouda deployment--in other words, an Arkouda deployment where all locales are deployed as Docker containers on Kubernetes--is possible. There are a few development, configuration, and testing tasks to convert the manual, stepwise Kubernetes deployment of Arkouda detailed in the proof-of-concept to one-step Helm deployment. 

1. Utility to retrieve the arkouda-locale pod IP addresses from the Kubernetes API. As discussed above, this list of arkouda-locale pod IP's will be combined with the arkouda-server IP address to generate the SSH_SERVERS list.
2. Utility to generate and set SSH_SERVERS env variable 
3. Logic to cat id_rsa.pub and pupulate ~/.ssh/authorized_keys
4. Logic to start openssh server
5. Kubernetes secret and container mount to load id_rsa/id_rsa.pub needed to SSH between containers
6. Updated Helm charts to mount id_rsa/id_rsa.pub in .ssh directory via Kubernetes secret
7. Utility that sets the request as well as limit cpu cores and memory k8s parameters per the[qthreads](https://chapel-lang.org/docs/usingchapel/tasks.html#controlling-the-number-of-threads) and [memMax](https://chapel-lang.org/docs/modules/standard/Memory/Diagnostics.html) parameters, respectively
8. Unified, streamlined Helm chart that manages the deployments and dependencies of arkouda-locale and arkouda-server
9. Updated configuration that uses [Multus](https://github.com/k8snetworkplumbingwg/multus-cni) for [Infiniband](https://www.mellanox.com/pdf/whitepapers/IB_Intro_WP_190.pdf) connections
10. Configuration logic that maps arkouda-server and arkouda-locale pods to IB addresses

(1) implemented as a KubernetesDao that queries the Kubernetes API via the Python client:

```
ubuntu@arkouda-server-6q5h8:/opt/install$ python3
Python 3.8.5 (default, May 27 2021, 13:30:53) 
[GCC 9.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import arkouda as ak
    _         _                   _       
   / \   _ __| | _____  _   _  __| | __ _ 
  / _ \ | '__| |/ / _ \| | | |/ _` |/ _` |
 / ___ \| |  |   < (_) | |_| | (_| | (_| |
/_/   \_\_|  |_|\_\___/ \__,_|\__,_|\__,_|
                                          

Client Version: 2020.7.7
>>> from arkouda.integration import KubernetesDao
>>> dao = KubernetesDao()
>>> ips = dao.get_pod_ips(namespace='arkouda', app_name='arkouda-server')
>>> ips
['172.17.0.20']
>>> 
```

The dao.get_pod_ips method invocation is wrapped in the [start-arkouda.sh](https://github.com/hokiegeek2/arkouda/blob/arkouda-cloud/start-arkouda.sh) script:

![](https://user-images.githubusercontent.com/10785153/121936182-57729100-cd17-11eb-9d74-53f121a11f62.png)

![](https://user-images.githubusercontent.com/10785153/121936055-327e1e00-cd17-11eb-8100-21d69d9c51e9.png)

![](https://user-images.githubusercontent.com/10785153/121936110-4295fd80-cd17-11eb-8605-986d5bbfc5ac.png)

(2), (3) and (4) implemented in shell scripts

For [arkouda-server](https://github.com/hokiegeek2/arkouda/blob/arkouda-cloud/start-arkouda-server.sh), the openssh server startup and ssh configuration is followed by logic to set the SSH_SERVERS env variable and start arkouda_server:

```
sudo service ssh start

mkdir ~/.ssh/
sudo cp ~/ssh-keys/id_rsa* ~/.ssh/
sudo chown -R ubuntu:ubuntu ~/.ssh/*
chmod -R 600 ~/.ssh/*

cat ~/.ssh/id_rsa.pub > ~/.ssh/authorized_keys

export LOCALE_IPS=$(python3 /opt/client/arkouda/integration.py 'arkouda' 'arkouda-locale')
export SSH_SERVERS="$MY_IP $LOCALE_IPS"

./arkouda_server -nl ${NUMLOCALES:-1} --memTrack=${MEMTRACK:-true} --authenticate=${AUTHENTICATE:-false} \
                 --logLevel=${LOG_LEVEL:-LogLevel.INFO}
```

For [arkouda-locale](https://github.com/hokiegeek2/arkouda/blob/arkouda-cloud/start-arkouda-locale.sh), the openssh server startup is followed by ssh configuration and starting a "keep-alive" function that keeps the arkouda-locale container running.  in order to host the arkouda_server process until the master arkouda_server-locale0 process terminates in the arkouda-server container:

```
sudo service ssh start

mkdir ~/.ssh/
sudo cp ~/ssh-keys/id_rsa* ~/.ssh/
sudo chown -R ubuntu:ubuntu ~/.ssh/*
chmod -R 600 ~/.ssh/*

cat ~/.ssh/id_rsa.pub > ~/.ssh/authorized_keys

/bin/bash -c -- "while true; do sleep 600; done;"
```

(5) Is implemented via the following kubectl command:

```
kubectl create secret generic arkouda-ssh --from-file=id_rsa --from-file=id_rsa.pub -n arkouda 
```

Mounted in the helm chart as follows:

```
volumeMounts:
  - name: ssh-keys
    mountPath: "/home/ubuntu/ssh-keys"

...

volumes:              
  - name: ssh-keys
    secret:
      secretName: arkouda-ssh 
```

Note: the key pair (id_rsa/id_rsa.pub) can be generated as follows:

```
ssh-keygen -t ed25519 -C
```

(8) Currently consists of two Helm charts that are executed in succession:

```
helm install -n arkouda arkouda-locale multilocale-dynamic-arkouda-locale-chart/
helm install -n arkouda arkouda-server multilocale-dynamic-arkouda-server-chart/
```

_It is critical that deployment of the arkouda-locale pods completes prior to deploying arkouda-server._ Otherwise, the arkouda-server pod will not discover all of the arkouda-locale IP addresses, which results in less locales than expected. An [umbrella chart](https://itnext.io/helm-3-umbrella-charts-standalone-chart-image-tags-an-alternative-approach-78a218d74e2d) can be used to handle the dependency between the arkouda-locale and arkouda-server Helm deployments.

_Docker Images for Pure Kubernetes Deployment of Arkouda_

There are two Docker images for the pure k8s Arkouda deployment: udp-arkouda-server-base and udp-dynamic-arkouda-server. The [udp-arkouda-server-base](https://github.com/hokiegeek2/arkouda/blob/arkouda-cloud/udp-arkouda-server-base) image does the following: 

1. Creates an ubuntu user w/ sudo privileges
2. Adds a ssh key for the ubuntu user
3. Installs openssh-server to enabling spawning Chapel locales via SSH
4. Builds a Chapel binary configured for a UDP CHPL_COMM_SUBSTRATE:

```
CHPL_COMM_SUBSTRATE=udp
CHPL_COMM=gasnet
CHPL_LAUNCHER=amudprun
```

The [udp-dynamic-arkouda-server](https://github.com/hokiegeek2/arkouda/blob/arkouda-cloud/udp-dynamic-arkouda-server) image does the following:

1. Builds arkouda_server configured to spawn Chapel locales via SSH over UDP
2. Installs the Arkouda client that accesses the Kubernetes API to retrieve the arkouda-locale pods
3. Adds the start-arkouda-server.sh and start-arkouda-locale.sh scripts used to launch arkouda_server-locale0 and an ssh server (start-arkouda-server.sh) or a stay alive process and an ssh server (start-arkouda-locale.sh)

_Building Pure Kubernetes Deployment Docker Images_

Building the Arkouda Server image involves an _important_ and _distinct_ requirement related to the check-zmq and check-hdf5 [make](https://github.com/Bears-R-Us/arkouda/blob/master/Makefile) targets: an id_rsa/id_rsa.pub ssh key pair that corresponds to an authorized key for the machine the Docker image; the reason for this requirement is that the make build must do a loopback on the build host machine. The ssh key pair is passed into the image and then deleted at the end of the build process as shown in the Dockerfile:

```
RUN rm -rf ~/.ssh/

ENTRYPOINT sh /opt/start-arkouda-server.sh
```

## Deploying and Monitoring Arkouda on k8s

Using the helm charts discussed above, deploy arkouda-locale first, confirm all the pods are running, and then deploy arkouda-server. If both the arkouda-locale and arkouda-server deployments proceeded normally, the kubectl command will show both types of pods running:

![](https://user-images.githubusercontent.com/10785153/121939387-fbaa0700-cd1a-11eb-86c8-3f7d3e94a858.png)

The kubectl logs with the arkouda-server pod will show (1) that all nodes within the SSH_SERVER list are accessible via SSH and (2) the arkouda_server-locale0 process started up normally:

![](https://user-images.githubusercontent.com/10785153/121939944-94d91d80-cd1b-11eb-91de-4ab5110c2336.png)

Accessing via the Python REPL shows ak.get_config() returns list of two Arkouda locales, both of which having Kubernetes pod hostnames:

![](https://user-images.githubusercontent.com/10785153/121940062-b4704600-cd1b-11eb-9613-49c974e232a1.png)

## Issues with Deploying Arkouda via udp/ssh

As of 20210628, there are two issues with Arkouda deployed via UDP/SSH Spawner that must be resolved, both of which are observed in Arkouda on Kubernetes as well as bare-metal Arkouda:

1. Strings object generation is exceptionally slow for several Strings object sizes and fails at sizes 1 million and above
2. array -> hdf5 writes work correctly, but reading hdf5 files into Arkouda arrays and Strings fail.

### Strings Generation

Generating a [Strings](https://arkouda.readthedocs.io/en/latest/usage/strings.html?highlight=strings) object involves reading in two Chapel arrays as each Strings object consists of two arrays: (1) bytes, a uint8 char array containing string char sequences separated by null uint8 characters and (2) offsets, which is an int array indicating where each string char sequence starts within the bytes array.

Generation of a 100000 size Strings object in a 3-node Arkouda-UDP-SSH Spawner-Kubernetes cluster takes approximately 2.5 minutes:

![](https://user-images.githubusercontent.com/10785153/123091899-e2c6e300-d3f7-11eb-8acd-a19700d10b6d.png)

Attempts at generating a one million-sized Strings object results in the Arkouda server cluster hanging indefinitely.

In contrast, generation of a 100 million size int array took ~ 110 ms and saving to hdf5 took ~ 350 ms:

![](https://user-images.githubusercontent.com/10785153/123088712-13a51900-d3f4-11eb-8d59-d1ecc73df237.png)

### HDF5 Reads

Reading in a 100 million-sized int array works incorrectly:

![](https://user-images.githubusercontent.com/10785153/123088918-51a23d00-d3f4-11eb-8312-07a4afbceaaa.png)

Using the native h5ls utility to inspect a set of three hdf5 files corresponding to a ten-member int array shows all the data was written correctly to hdf5:

![](https://user-images.githubusercontent.com/10785153/123135475-d8204400-d41f-11eb-8c67-845b15ec3424.png)

Importantly, the same hdf5 read error is also observed in a three locale, bare-metal Arkouda-UDP-SSH Spawner cluster, so the observed read errors are not specific to a Kubernetes and/or Docker deployment:

![](https://user-images.githubusercontent.com/10785153/123132713-06e8eb00-d41d-11eb-969e-7ba341424902.png)

Additional testing w/ Arkuouda-UDP-SSH Spawner threw an HDF5 lib error:

![](https://user-images.githubusercontent.com/10785153/123820135-55d4cb80-d8c8-11eb-9b9b-b365a87e2059.png)

As detailed in the Arkouda Cloud Study [issue](https://github.com/Bears-R-Us/arkouda/issues/770), it appears that multiple, distributed threads read each HDF5 file into Chapel. Consequently (confirmed by a core Chapel developer), the Chapel HDF5 read logic requires all files to be on shared, distributed file system in order to enable parallel reads across multiple locales.

## Arkouda on Slurm from Jupyterhub

Another potential option for deploying and accessing Arkouda via Kubernetes is to deploy Arkouda on an external Slurm cluster from Jupyterhub on Kubernetes. 

Specifically, there is a python project entitled [slurm-jupyter](https://slurm-jupyter.readthedocs.io/en/latest/running-a-server.html#running-slurm-jupyter) which enables access to a Slurm cluster via a Jupyter notebook environment. Included in slurm-jupyter is a Slurm job submission UI:

![](https://user-images.githubusercontent.com/10785153/123512630-7f86bc00-d656-11eb-8e62-f276b3001f00.png)

The slurm-jupyter kernel can be [integrated](https://jupyterhub.readthedocs.io/en/stable/reference/config-user-env.html) into Jupyterhub, the combination of which will enable launching Arkouda on an external Slurm cluster from Kubernetes.
