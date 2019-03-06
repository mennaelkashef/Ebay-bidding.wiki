# Minikube
1. Install Minikube: steps [here](https://kubernetes.io/docs/tasks/tools/install-minikube/)
2. Run Minikube using `$ minikube start` If you want to change the VM driver add the appropriate --vm-driver=xxx flag to `$ minikube start`. Check the available options [here](https://kubernetes.io/docs/setup/minikube/#quickstart)
3. In order to be able to run at most three services with all their dependencies authentication, mysql, redis, elasticsearch etc. 4GB of memory is needed to be allocated to minikube. For vitualBox run `$ VBoxManage modifyvm minikube --memory 4096`. To make sure that the memory was allocated successfully you can check vm info by running `$ VBoxManage showvminfo minikube`. For more commands, check [here](https://www.virtualbox.org/manual/ch08.html#vboxmanage-cmd-overview)
4. Create the development namespace using the provided file `$ kubectl create -f PATH_TO_FILE/dev-namespace.yml`
5. Set max VM max map count (required for ES 6.3). 
```bash
$ minikube ssh
$ sudo sysctl -w vm.max_map_count=262144
```
6. For each service, build local docker image inside minikube's docker daemon [here](#build-local-images)
7. Add all needed deployments, services, jobs etc using `$ kubectl -n development apply -f PATH_TO_FILE/FILE_NAME.yml`. Check examples [here](#deploying-core-example)
8. After applying the ingresses files. Check minikube's ip by running `$ minikube ip` and then add this ip to the hosts file and map it to the url of your choice .e.g `192.168.99.123  minikube.instabug.com`


## Build Local Images
1. Make sure you're using the Docker daemon from minikube by running this command `eval $(minikube docker-env)
`
2. run `docker build . -t IMAGE_NAME:IMAGE_TAG` inside the service you want to build.
3. In the service's deployment file replace IMAGE_NAME:IMAGE_TAG with the IMAGE_NAME:IMAGE_TAG you've chosen 



### Deploying Core Example
```bash
$ eval $(minikube docker-env)
```

Inside backend dir
```bash
$ docker build . -t backend-core:development
```

core.yaml
```yaml
.
.
image: backend-core:development
imagePullPolicy: IfNotPresent
.
.
```

```bash
$ kubectl -n development apply -f PATH_TO_OPS/Ops/kubernetes/local-dev-env/core-svc.yaml
$ kubectl -n development apply -f PATH_TO_OPS/Ops/kubernetes/local-dev-env/core.yaml
```
