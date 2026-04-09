# TD3 - Kubernetes avec Minikube

TP de déploiement d'une application Java sur Kubernetes en utilisant Minikube.

Image Docker : [hatchi03/myservice:1](https://hub.docker.com/repository/docker/hatchi03/myservice/general)

## Prérequis

- [Docker Desktop](https://www.docker.com/get-started)
- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- kubectl (installé avec Minikube)

Démarrer Minikube :

```bash
minikube start
minikube dashboard
```

## Créer un Deployment depuis Docker Hub

```bash
kubectl create deployment myservice --image=hatchi03/myservice:1
```

Vérifier que le pod est en état Running :

```bash
kubectl get pods
```

## Explorer le pod

Obtenir les informations détaillées du pod :

```bash
kubectl describe pods
```

Entrer dans le conteneur en mode interactif :

```bash
kubectl get pods
kubectl exec -it <nom-du-pod> -- /bin/bash
ls
exit
```

## Exposer via NodePort

```bash
kubectl expose deployment myservice --type=NodePort --port=8080
```

Récupérer l'URL du service :

```bash
minikube service myservice --url
```

Tester dans le navigateur. Le service doit afficher "hello".

## Scaling à 2 réplicas

```bash
kubectl scale --replicas=2 deployment/myservice
kubectl get pods
```

Deux pods doivent maintenant être en cours d'exécution.

## LoadBalancer

Supprimer le service NodePort existant puis créer un LoadBalancer :

```bash
kubectl delete service myservice
kubectl expose deployment myservice --type=LoadBalancer --port=8080
minikube service myservice --url
```

Tester dans le navigateur.

## Déploiement via fichiers YAML

Supprimer les ressources existantes :

```bash
kubectl delete service myservice
kubectl delete deployment myservice
```

Appliquer les fichiers YAML :

```bash
kubectl apply -f myservice-deployment.yml
kubectl apply -f myservice-service.yml
```

Ou avec le LoadBalancer :

```bash
kubectl apply -f myservice-loadbalancing-service.yml
```

## Ingress avec NGINX

### Activer le contrôleur Ingress

```bash
minikube addons enable ingress
kubectl get pods -n ingress-nginx
```

Attendre que le contrôleur soit en état Running.

### Déployer le service en NodePort et appliquer l'Ingress

```bash
kubectl apply -f myservice-deployment.yml
kubectl apply -f myservice-service.yml
kubectl apply -f ingress.yml
```

### Configurer /etc/hosts (Mac)

```bash
sudo sh -c 'echo "127.0.0.1 myservice.info" >> /etc/hosts'
```

### Activer le tunnel Minikube

```bash
minikube addons enable ingress-dns
minikube tunnel
```

Tester dans le navigateur : http://myservice.info/

## Nettoyage

```bash
kubectl delete -f ingress.yml
kubectl delete service myservice
kubectl delete deployment myservice
```
