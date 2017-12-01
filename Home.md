### Docker 
Create and run:

    docker run -it --rm -p 8080:8080 tomcat-8.5 /bin/bash

Execute in container:

    docker exec -it 91112dc987cd   /bin/bash

Mount volume in container:

docker run -v /dev/my-app:/var/app myapp

### Kubernetes
    kubectl get pods
    kubectl get services
    kubectl get nodes
    kubectl run tomcat854 --image=registry.eu-de.bluemix.net/maks_s/tomcat-8.5:1 --expose --port=8080
    kubectl exec -it  test-1910323299-l95t9 -- /bin/bash
    kubectl get pod tomcat8store -o yaml --export > tomcat8store-pod.yaml

### Bluemix 

    kubectl get pods
    kubectl get services

Persist volumes

    kubectl get pv
    kubectl get pvc
    kubectl describe pvc
 

To know External IP:

    bx cs workers mycluster


