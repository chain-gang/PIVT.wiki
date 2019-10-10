When working with minikube:

**openssl error: vm date out of sync**

Sometimes, it's possible that if you start the VM some time before the network, the VM `date` will get out of sync with that of your host. This causes an openssl certificate error "cert not valid until later date", because the fabric CA's use the host's date on creation of the openssl cert. You can run the below command to resync minikube's clock to that of your host: 

```
minikube ssh -- docker run -i --rm --privileged --pid=host debian nsenter -t 1 -m -u -n -i date -u $(date -u +%m%d%H%M%Y)
``` 

Reference: https://github.com/kubernetes/minikube/issues/1378
