**# ### KUBERNETES INSTALL PROD CLUSTER ON CENTOS WIKI - 
VIDEO BY TUNE TO LINUX HERE:https://www.youtube.com/watch?v=E3h8_MJmkVU**

# **PREREQUISITES**
Hardware requirement: 2 CPU and 2 GB RAM

Set hostname and update /etc/host file for local name resolution.

`sudo hostnamectl set-hostname kube-master`

`sudo hostnamectl set-hostname kube-worker`

Add worker and master hostname to each node hosts file.

`sudo vi /etc/hosts`


Disable swap on all nodes.
 
`sudo vi /etc/fstab `

Then run...

`sudo swapoff -a`

Add firewall rules for kubernetes service endpoint & kubelet.
 
`sudo firewall-cmd --permanent --add-port=6443/tcp `

`sudo firewall-cmd --permanent --add-port=10250/tcp`

Letting iptables see bridged traffi on all nodes...
 
`cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf `

`net.bridge.bridge-nf-call-ip6tables = 1 `

`net.bridge.bridge-nf-call-iptables = 1 `

`EOF `

LOAD SYSTEMCTL CONFIG on all nodes...

`sudo sysctl --system`

## Add kubnenetes repository on all nodes. 

`cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo`

`[kubernetes]`

`name=Kubernetes`

`baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-\$basearch`

`enabled=1`

`gpgcheck=1`

`gpgkey=https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg`

`exclude=kubelet kubeadm kubectl`

`EOF`


### # Set SELinux in permissive mode (effectively disabling it) on all nodes.

`sudo setenforce 0`

`sudo sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config`

Install helpftl utilities on all nodes...

`sudo yum install -y yum-utils device-mapper--persistent-data lvm2`

Install kubelet kubeadm and kubectl and start kubelet on all nodes.

sudo yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes

sudo systemctl enable --now kubelet

### Add Docker repository and and install docker on all nodes...

`sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo && sudo yum update -y && sudo yum install containerd.io docker-ce docker-ce-cli`

Create a overlay2 docker configuration file. You may need to su to root.

`mkdir /etc/docker`

`cat > /etc/docker/daemon.json <<EOF`

`{` 

  `"exec-opts": ["native.cgroupdriver=systemd"],`

  `"log-driver": "json-file",`

  `"log-opts":`

   { 
`    "max-size": "100m" },`

`    "storage-driver": "overlay2",`

`    "storage-opts": [ "overlay2.override_kernel_check=true" ]`

`}`

`EOF`


Add docker to systemd. 

`mkdir -p /etc/systemd/system/docker.service.d `

`systemctl daemon-reload `

`systemctl restart docker `

`systemctl enable docker`


Install kubeadm and other important packages on all nodes.

sudo yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes

systemctl enable --now kubelet

BUILD CRI-DOCKERD PER: https://github.com/Mirantis/cri-dockerd

The default network plugin for cri-dockerd is set to cni on Linux. To change this, --network-plugin=${plugin} can be passed in as a command line argument if invoked manually, or the systemd unit file (/usr/lib/systemd/system/cri-docker.service if not enabled yet, or /etc/systemd/system/multi-user.target.wants/cri-docker.service as a symlink if it is enabled) should be edited to add this argument, followed by systemctl daemon-reload and restarting the service (if running)

git clone https://github.com/Mirantis/cri-dockerd.git

The above step creates a local directory called cri-dockerd which you will need for the following steps.

To build this code (in a POSIX environment):

`mkdir bin`

`VERSION=$((git describe --abbrev=0 --tags | sed -e 's/v//') || echo $(cat VERSION)-$(git log -1 --pretty='%h')) PRERELEASE=$(grep -q dev <<< "${VERSION}" && echo "pre" || echo "") REVISION=$(git log -1 --pretty='%h')`

`go build -ldflags="-X github.com/Mirantis/cri-dockerd/version.Version='$VERSION}' -X github.com/Mirantis/cri-dockerd/version.PreRelease='$PRERELEASE' -X github.com/Mirantis/cri-dockerd/version.BuildTime='$BUILD_DATE' -X github.com/Mirantis/cri-dockerd/version.GitCommit='$REVISION'" -o cri-dockerd`


To build for a specific architecture, add ARCH= as an argument, where ARCH is a known build target for golang

*****To install, on a Linux system that uses systemd, and already has Docker Engine installed

`# Run these commands as root`


`###Install GO###`

`wget https://storage.googleapis.com/golang/getgo/installer_linux`

`chmod +x ./installer_linux`

`./installer_linux`

`source ~/.bash_profile`


`cd cri-dockerd`

`mkdir bin`

`go build -o bin/cri-dockerd`

`mkdir -p /usr/local/bin`

`install -o root -g root -m 0755 bin/cri-dockerd /usr/local/bin/cri-dockerd`

`cp -a packaging/systemd/* /etc/systemd/system`

`sed -i -e 's,/usr/bin/cri-dockerd,/usr/local/bin/cri-dockerd,' /etc/systemd/system/cri-docker.service`

`systemctl daemon-reload`

`systemctl enable cri-docker.service`

`systemctl enable --now cri-docker.socket`


### LAUNCH CLUSTER

`kubeadm init --pod-network-cidr 10.244.0.0/16 --apiserver-advertise-address=192.xxx.xxx.xxx <=== master node ip address`

To start using your cluster, you need to run the following as a regular user:

`mkdir -p $HOME/.kube`
`sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config`
`sudo chown $(id -u):$(id -g) $HOME/.kube/config`

You should now deploy a Pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
/docs/concepts/cluster-administration/addons/

1. APPLY CNI CONTAINER PER: https://kubernetes.io//docs/concepts/cluster-administration/addons/ 

`kubectl apply -f https://github.com/weaveworks/weave/releases/download/v2.8.1/weave-daemonset-k8s.yaml`

You can now join any number of machines by running the following on each node
as root:

`kubeadm join <control-plane-host>:<control-plane-port> --token <token> --discovery-token-ca-cert-hash sha256:<hash>`

optional TAB COMPLETION
`yum install bash-completion echo "source <(kubectl completion bash)" >> ~/.bashrc`

