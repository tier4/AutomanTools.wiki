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