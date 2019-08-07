## Install VirtualBox  
```
URL => https://download.virtualbox.org/virtualbox/6.0.10/VirtualBox-6.0.10-132072-OSX.dmg
```

## Install kubectl  
```
brew install kubectl
```

## Install minikube
* Check if virtualisation is supported on MacOS. If you see VMX in the output (should be coloured), the VT-x feature is enabled in your machine.  
```
sysctl -a | grep -E --color 'machdep.cpu.features|VMX'
``` 

* Go ahead and install minikube  
```
brew cask install minikube
```

## Start minikube
```
minikube start
```