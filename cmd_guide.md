# K8s + Kind Cheat Sheet (Minimal)

## Kind (Cluster)

kind create cluster --name demo
kind get clusters
kind delete cluster --name demo
kind load docker-image <image> --name demo

## Kubernetes Basics

kubectl cluster-info
kubectl get nodes
kubectl get pods
kubectl get svc
kubectl get all

## Deploy / Apply

kubectl apply -f .
kubectl delete -f .

## Debug

kubectl logs <pod>
kubectl describe pod <pod>
kubectl get events

## Exec

kubectl exec -it <pod> -- sh

## Networking

kubectl port-forward svc/<service> 5432:5432

## Scale / Restart

kubectl scale deployment <name> --replicas=0
kubectl rollout restart deployment <name>
