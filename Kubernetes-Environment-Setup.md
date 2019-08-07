# Kubernetes Tools Installation Guide

## Install VirtualBox  
```
URL => https://download.virtualbox.org/virtualbox/6.0.10/VirtualBox-6.0.10-132072-OSX.dmg
```

## Install kubectl  
```
brew install kubectl
```
[[images/InstallKubectl.png]]

[[images/VerifyKubectl.png]]

## Install minikube
* Check if virtualisation is supported on MacOS. If you see VMX in the output (should be coloured), the VT-x feature is enabled in your machine.  
```
sysctl -a | grep -E --color 'machdep.cpu.features|VMX'
``` 
[[images/VerifyVirtualization.png]]

* Go ahead and install minikube  
```
brew cask install minikube
```
[[images/InstallMinikube.png]]

## Start minikube
```
minikube start
```
[[images/StartMinikube.png]]