### Docker 
Create and run:

    docker run -it --rm -p 8080:8080 tomcat-8.5 /bin/bash

Execute in container:
    
    docker exec -it 91112dc987cd   /bin/bash

Mount volume in container:
    
    docker run -v /dev/my-app:/var/app myapp

Commit container as new images
    
    docker commit  c749ce4460a5 tomcat-8.5:7

### Kubernetes
    kubectl get pods
    kubectl get services
    kubectl get nodes
    kubectl run tomcat854 --image=registry.eu-de.bluemix.net/maks_s/tomcat-8.5:1 --expose --port=8080
    kubectl exec -it  test-1910323299-l95t9 -- /bin/bash
    kubectl get pod tomcat8store -o yaml --export > tomcat8store-pod.yaml

### Bluemix 

    bx login
    bx cs clusters
    bx cs cluster-config mycluster
    export KUBECONFIG=/Users/<user_name>/.bluemix/plugins/container-service/clusters/<pr_firm_cluster>/kube-config-prod-dal10-pr_firm_cluster.yml
#### Add docker image to registry
    bx cr login
    bx cr namespace-add maks_s
    docker tag tomcat-8.5:7 registry.eu-de.bluemix.net/maks_s/tomcat-8.5:7
    docker push registry.eu-de.bluemix.net/maks_s/tomcat-8.5:7

#### Info:
    bx cs init
    bx cs cluster-config mycluster
    kubectl get pods
    kubectl get services
    kubectl describe pod tomcat8-1190008683-0n05n

#### Persist volumes
    kubectl get pv
    kubectl get pvc
    kubectl describe pvc
 

##### To know External IP:

    bx cs workers mycluster
