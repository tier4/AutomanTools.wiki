We introduce to install AutomanTools on local machine with minikube.

In the future, we will show you how to deploy GKE, Amazon EKS and AKS

### Spec Recommendation
* Generic x86
  + Intel Core i7 (preferred), Core i5, Atom
  + Over 4GB of main memory
  + More than 30GB of SSD

### Prepare
In host machine
* Install vagrant
* Git clone AutomanTools

### Provision of Infrastructure
```
git clone git@github.com:tier4/AutomanTools.git
cd AutomanTools/setup/vagrant
vagrant up
```

### Prepare Docker Images
In host machine
```
vagrant ssh
```

In virtual machine
```
mkdir ~/kube && cd ~/kube
git clone git@github.com:tier4/AutomanTools.git
git clone git@github.com:tier4/automan-rosbag-analyzer.git
git clone git@github.com:tier4/automan-rosbag-extractor.git
git clone git@github.com:tier4/automan-annotation-archiver.git

cd ~/kube/AutomanTools
sudo docker build -t automan-labeling-app .

cd ~/kube/automan-rosbag-analyzer
sudo docker build -t automan-rosbag-analyzer .

cd ~/kube/automan-rosbag-extractor
sudo docker build -t automan-rosbag-extractor .

cd ~/kube/automan-annotation-archiver
sudo docker build -t automan-annotation-archiver .
```

### Deploy

In virtual machine

[terminal1]
```
sudo minikube config set kubernetes-version v1.14.2
sudo minikube start --vm-driver none

sudo chown -R ${USER}:${USER} ${HOME}/.kube
sudo chown -R ${USER}:${USER} ${HOME}/.minikube

sudo minikube dashboard
```

[terminal2]
```
kubectl proxy --address=0.0.0.0 --accept-hosts='.*'
```

[terminal3]
```
cd ~/kube/AutomanTools/
sh bin/deploy.sh
```

### Check it out
http://\<vagrant-host\>:30080







# Installation Guide for Kubernetes
- OS: Ubuntu 16.04
- RAM: 4GB
- Disk: 30GB

## Ansible

### Install ansible

```
sudo apt update
sudo apt -y install software-properties-common && \
sudo apt-add-repository --yes --update ppa:ansible/ansible && \
sudo apt -y install ansible
```

### Clone AutomanTools & run ansible-playbook

```
mkdir ~/kube && cd ~/kube
git clone https://github.com/tier4/AutomanTools.git
cd ~/kube/AutomanTools/setup/vagrant
```

#### Local Host
```
ansible-playbook -i localhost automan-labeling.yaml
```

#### Other Hosts
- If you want to run `ansible-playbook` in another machine, edit `AutomanTools/setup/vagrant/hosts` file and run below command.
```
ssh ${other-host}
ansible-playbook -i hosts automan-labeling.yaml
```

#### Vagrant
```
vagrant up
```

## Change user

```
su automan
```
- `ansible-playbook` created new user
- default password: `automan`

## Prepare Docker Images

```
mkdir ~/kube && cd ~/kube
git clone https://github.com/tier4/AutomanTools.git
git clone https://github.com/tier4/automan-rosbag-analyzer.git
git clone https://github.com/tier4/automan-rosbag-extractor.git
git clone https://github.com/tier4/automan-annotation-archiver.git

cd ~/kube/AutomanTools
docker build -t automan-labeling-app .
cd ~/kube/automan-rosbag-analyzer
docker build -t automan-rosbag-analyzer .
cd ~/kube/automan-rosbag-extractor
docker build -t automan-rosbag-extractor .
cd ~/kube/automan-annotation-archiver
docker build -t automan-annotation-archiver .
```

## Deploy

### Setup dashboard
```
# Terminal1
sudo minikube start --vm-driver none
sudo minikube dashboard
```

```
# Terminal2
kubectl proxy --address=0.0.0.0 --accept-hosts='.*'
```

### Deploy images

```
# Terminal3
cd ~/kube/AutomanTools/
sh bin/deploy.sh
```

## Access

### Automan (labeling tool)

```
http://<AUTOMAN_URL>:30080/
```

### Kubernetes dashboard

```
http://<AUTOMAN_URL>:8001/api/v1/namespaces/kubernetes-dashboard/services/http:kubernetes-dashboard:/proxy/
```