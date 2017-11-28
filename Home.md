
### Docker 
docker run -it --rm -p 8080:8080 tomcat-8.5 /bin/bash


### Kubernetes
kubectl  get pods
kubectl get services
kubectl get nodes
kubectl run tomcat854 --image=registry.eu-de.bluemix.net/maks_s/tomcat-8.5:1 --expose --port=8080
bectl exec -it  test-1910323299-l95t9 -- /bin/bash

### Bluemix 
To know External IP:
bx cs workers mycluster

