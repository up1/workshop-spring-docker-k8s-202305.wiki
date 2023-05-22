# Deployment with K8S
* [minikube](https://minikube.sigs.k8s.io/docs/start/)
* [kubectl](https://kubernetes.io/docs/tasks/tools/)

## Step 0 :: Start K8s cluster with minikube
```
$minikube start
$minikube status                          
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

Cluster information
```
$kubectl cluster-info
```

Get nodes
```
$kubectl get node

NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   59s   v1.26.3
```

## Step 1 :: Architecture to deploy service
```mermaid
graph TD;
    Client-->Ingress;
    Ingress-->Service;
    Service-->Pod1;
    Service-->Pod2;
    Service-->Pod3;
```

## Step 2 :: Create Manifest file of K8s

Deployment
```
$cd k8s
$kubectl apply -f hello-deployment.yml
$kubectl get pod,deploy,rs

$kubectl get pod          
NAME                              READY   STATUS    RESTARTS   AGE
springboot-app-77754ff459-g2hfw   1/1     Running   0          14s
springboot-app-77754ff459-kplns   1/1     Running   0          14s
springboot-app-77754ff459-m9hlt   1/1     Running   0          14s
```

Service
```
$kubectl apply -f hello-service.yml

$kubectl get svc
NAME            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
hello-service   ClusterIP   10.100.122.79   <none>        8080/TCP   39s
kubernetes      ClusterIP   10.96.0.1       <none>        443/TCP    15m
```

Forward port
```
$minikube service hello-service --url

or

$kubectl port-forward service/hello-service 8080:8080
```

Access with url = http://127.0.0.1:8080/hello/somkiat


## Step 3 :: Create Ingress Controller
* Route traffic from outside

Enable ingress in minikube
```
$minikube addons enable ingress

// Start tunnel
$minikube tunnel
```

Create ingress controller
```
$kubectl apply -f ingress.yml

$kubectl get ingress  
NAME           CLASS   HOSTS   ADDRESS        PORTS   AGE
demo-ingress   nginx   *       192.168.49.2   80      2m24s

$kubectl describe ingress demo-ingress
```

Access with url = http://127.0.0.1:8080/service1/hello/somkiat

## [K8s dashboard UI](https://minikube.sigs.k8s.io/docs/handbook/dashboard/)
```
$minikube dashboard --url
```

## Delete all resources
```
$kubectl delete -f hello-deployment.yml
$kubectl delete -f hello-service.yml
$kubectl delete -f ingress.yml
```

## Delele minikube cluster
```
$minikube stop
$minikube delete --all
```


