---Create namespaces and pods
kubectl create namespace ns-1
kubectl create namespace ns-2

kubectl run demo-app-0 --image=nginx
kubectl run demo-app-1 --image=nginx --namespace=ns-1
kubectl run demo-app-2 --image=nginx --namespace=ns-2


 Verify the initial communication between demo-app-1 and demo-app-2:
 # ns-1 → ns-2
     kubectl exec -it demo-app-1 -n ns-1 -- curl 10.42.1.6:80

# default → ns-2
    kubectl exec -it demo-app-0 -- curl 10.42.1.6:80
 ............................................................................................


 ---Network Policy to Deny All Communication:> vim deny_all_connection.yaml

 apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
    name: deny-all-connection
    namespace: ns-2
spec:
    podSelector: {}
    policyTypes:
    - Ingress


This is a Network Policy that is applied to all pods in the ns-2 namespace because the podSelector is empty braces. The policyTypes is the ingress policy and 
since we have not defined any ingress rules so this policy effectively denies all incoming traffic to all pods in the ns-2 namespace.
Use the following command to apply the policy:

kubectl create -f deny_all_connection.yaml 

agin verfied : 
# ns-1 → ns-2
    kubectl exec -it demo-app-1 -n ns-1 -- curl 10.42.1.6:80

 # default → ns-2
    kubectl exec -it demo-app-0 -- curl 10.42.1.6:80

........................................................................

# Network Policy to Allow connections from ns-1 & default :> accept_ns1_connection.yaml

apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: accept-from-ns1-and-default
  namespace: ns-2
spec:
  podSelector: {}
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: ns-1
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: default
  ports:
  - protocol: TCP
    port: 80

    
# Delete the previous network policy applied to demo-app-2:
    kubectl delete networkpolicies -n ns-2 --all

  # Now create the new network policy for demo-app-2:
       kubectl create -f accept_ns1_connection.yaml

  then test again : 
  # ns-1 → ns-2
    kubectl exec -it demo-app-1 -n ns-1 -- curl 10.42.1.6:80

   # default → ns-2
    kubectl exec -it demo-app-0 -- curl 10.42.1.6:80


