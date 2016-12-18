# Minikube for Linux-over-Windows users

Instructions for setting up a minikube VM on Windows.
Assumptions:
 - An existing Linux VM
 - Docker and kubectl installed
 - Running on top Virtualbox (that can probably be relaxed)

### Download minikube/kubectl for Windows
- https://storage.googleapis.com/minikube/releases/v0.12.2/minikube-windows-amd64.exe
- http://storage.googleapis.com/kubernetes-release/release/v1.4.3/bin/windows/amd64/kubectl.exe
- Rename to `minikube.exe` for convenience
 
### Start the minikube VM
- `minikube.exe start`
 
### Ensure VMs are on the same network
- Minikube seems to always create a new host-only adapter in Virtualbox, instead of reusing an existing one.
- After creating the minikube VM, make sure your linux VM is configured to use the same Host-only network adapter.
- Note: do not change the minikube VM adapter, but rather change the linux VM one.

### Get the minikube cluster IP
- `minikube.exe ip`

### Configure the minikube VM with a static IP
- `minikube.exe ssh "echo 'pkill udhcpc && ifconfig eth1 <minikube IP> netmask 255.255.255.0 broadcast <minikube broadcast IP> up' | sudo tee /var/lib/boot2docker/bootsync.sh > /dev/null"`
- Replace `<minikube IP>` with the minikube cluster IP.
- Replace `<minikube broadcast IP>` with the broadcast address of the `<minikube IP>/24` network.
- For example, if `<minikube IP>` is `192.168.99.100`, then `<minikube broadcast IP>` is `192.168.99.255`.
- Whenever a minikube VM restart is needed (e.g., after a Windows restart), make sure to start the VM using `minikube.exe start`, and not via Virtualbox.

### Get the minikube access token:
- `kubectl.exe get secrets`
- `kubectl.exe describe secret <default token name>`
  
### Configure kubectl *within your linux VM*
- `kubectl config set-cluster minikube --server=https://<minikube IP>:8443 --insecure-skip-tls-verify=true`
- `kubectl config set-credentials minikube --token=<minikube token>`
- `kubectl config set-context minikube --cluster=minikube --user=minikube`
- `kubectl config use-context minikube`

### Configure docker *within your linux VM*
- This is needed only if you want direct access to the docker daemon within the minikube VM (e.g., do build local docker images)
- Copy `C:\Users\<your username>\.minikube\certs` into `~/.minikube/certs` within your VM
- Add the following into `~/.profile`:
```sh
export MINIKUBE_IP="<minikube IP>"` into
```
- Add the following into `~.bash_aliases`:
```sh
alias minikube-docker-env-set="source ~/.minikube/minikube-docker-env set"
alias minikube-docker-env-unset="source ~/.minikube/minikube-docker-env unset"
alias minikube-docker-env-status="source ~/.minikube/minikube-docker-env status"
```
- Add the following into `~/.minikube/minikube-docker-env`:
```sh
#!/bin/bash
MINIKUBE_HOST=tcp://$MINIKUBE_IP:2376
if [ "$1" == "set" ]; then
    export DOCKER_HOST=$MINIKUBE_HOST
    export DOCKER_TLS_VERIFY=1
    export DOCKER_CERT_PATH=~/.minikube/certs
    export DOCKER_API_VERSION=1.23
elif [ "$1" == "unset" ]; then
    unset DOCKER_HOST
    unset DOCKER_TLS_VERIFY
    unset DOCKER_CERT_PATH
    unset DOCKER_API_VERSION
elif [ "$1" == "status" ]; then
    if [ "$DOCKER_HOST" == "$MINIKUBE_HOST" ]; then
        echo "set"
    else
        echo "unset"
    fi
else
    echo "usage: $0 set|unset|status"
    exit 1
fi
```