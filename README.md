# 🚀 Déploiement Spring Boot sur Kubernetes (Minikube)

Ce projet illustre le déploiement d'une application **Spring Boot** conteneurisée sur un cluster **Kubernetes** local en utilisant **Minikube**. Il sert de démonstration pratique pour comprendre les concepts fondamentaux de l'orchestration de conteneurs dans une architecture microservices.

## 🛠️ Technologies Utilisées

*   **Java 17** : Langage de programmation.
*   **Spring Boot** : Framework pour le développement de l'application.
*   **Docker** : Pour la conteneurisation de l'application.
*   **Kubernetes (K8s)** : Pour l'orchestration des conteneurs.
*   **Minikube** : Pour exécuter un cluster Kubernetes localement.
*   **Maven** : Outil de gestion de dépendances et de build.

## 📋 Prérequis

Avant de commencer, assurez-vous d'avoir installé les outils suivants sur votre machine :

*   [Java Development Kit (JDK) 17](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)
*   [Docker](https://www.docker.com/products/docker-desktop)
*   [Minikube](https://minikube.sigs.k8s.io/docs/start/)
*   [Kubectl](https://kubernetes.io/docs/tasks/tools/)
*   Maven (optionnel si vous utilisez le wrapper `mvnw` inclus)

---

## 🏗️ Structure du Projet

L'architecture des fichiers du projet est organisée comme suit :

```
demo-k8s/
├── src/
│   └── main/
│       ├── java/com/example/demok8s/
│       │   ├── DemoK8sApplication.java      # Point d'entrée de l'application
│       │   └── api/HelloController.java     # Contrôleur REST
│       └── resources/
│           └── application.properties       # Configuration Spring Boot
├── k8s/                                     # Manifestes Kubernetes
│   ├── configmap.yaml                       # Configuration externalisée
│   ├── deployment.yaml                      # Définition du déploiement
│   └── service.yaml                         # Exposition du service
├── Dockerfile                               # Instructions de construction de l'image
└── pom.xml                                  # Descripteur Maven
```

---

## 🚀 Guide de Démarrage

Suivez ces étapes pour déployer l'application sur votre cluster local.

### 1. Compilation du projet
Générez l'artefact JAR de l'application (le fichier sera créé dans `target/demo-k8s-0.0.1-SNAPSHOT.jar`).

```bash
./mvnw clean package -DskipTests
```

### 2. Construction de l'image Docker
Créez l'image Docker de l'application.

```bash
docker build -t demo-k8s:1.0.0 .
```

### 3. Initialisation de Minikube
Démarrez votre cluster Minikube avec le driver Docker.

```bash
minikube start --driver=docker
```

### 4. Chargement de l'image dans Minikube
Pour que Minikube puisse accéder à l'image locale que vous venez de créer :

```bash
minikube image load demo-k8s:1.0.0
```

### 5. Préparation de l'environnement Kubernetes
Créez un namespace dédié pour isoler les ressources de ce laboratoire.

```bash
kubectl create namespace lab-k8s
```

### 6. Déploiement des ressources
Appliquez les fichiers de configuration Kubernetes dans l'ordre suivant :

```bash
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

### 7. Vérification du déploiement
Assurez-vous que tous les composants fonctionnent correctement.

```bash
# Vérifier l'état des pods
kubectl get pods -n lab-k8s

# Vérifier les services exposés
kubectl get svc -n lab-k8s

# Consulter les logs d'un pod spécifique
kubectl logs -f <pod-name> -n lab-k8s
```

---

## 🧪 Test et Validation

Plusieurs méthodes permettent de tester l'application déployée.

### Méthode A : Accès interne (via `kubectl exec`)
Simulez une requête depuis l'intérieur du cluster.

```bash
kubectl exec -n lab-k8s <pod-name> -- wget -O- -q http://localhost:8080/api/hello
```

### Méthode B : Port-Forwarding (Recommandé pour le débug)
Transférez le port du service vers votre machine locale.

```bash
kubectl port-forward -n lab-k8s svc/demo-k8s-service 9090:8080
```
👉 Accédez ensuite à : `http://localhost:9090/api/hello`

### Méthode C : URL du Service Minikube
Obtenez l'URL directe exposée par Minikube.

```bash
minikube service demo-k8s-service -n lab-k8s --url
```

### Résultat Attendu
La réponse JSON suivante confirme que l'application lit correctement la configuration :

```json
{
  "message": "Hello from ConfigMap in Kubernetes",
  "status": "OK"
}
```

### 📸 Captures d'écran
Ci-dessous les résultats visuels des tests et du déploiement :

![Résultat du test](image.png)
![Interface ou Logs](image-1.png)
![Autre vue du déploiement](image-2.png)

---

## 📝 Détails de la Configuration

### ConfigMap (`k8s/configmap.yaml`)
Permet d'injecter la configuration sans reconstruire l'image.
```yaml
data:
  app.message: "Hello from ConfigMap in Kubernetes"
```

### Deployment (`k8s/deployment.yaml`)
Définit comment l'application est déployée et scalée.
*   **Répliques** : 2 instances (pour la haute disponibilité).
*   **Image** : `demo-k8s:1.0.0`
*   **Sondes (Probes)** :
    *   *Readiness* : `/api/hello` (Vérifie si l'app est prête à recevoir du trafic).
    *   *Liveness* : `/actuator/health` (Vérifie si l'app est toujours en vie).

### Service (`k8s/service.yaml`)
Expose l'application.
*   **Type** : `NodePort` (Accessible via un port sur chaque nœud).
*   **Port Interne** : 8080
*   **NodePort** : 30080

---

## � API Endpoints

| Endpoint | Méthode | Description |
|----------|---------|-------------|
| `/api/hello` | `GET` | Retourne le message configuré et le statut. |
| `/actuator/health` | `GET` | Indique l'état de santé de l'application (UP/DOWN). |

---

## 🔧 Aide-mémoire & Dépannage

### Commandes Kubectl Utiles
```bash
# Lister les pods avec plus de détails (IP, Node)
kubectl get pods -n lab-k8s -o wide

# Obtenir les détails complets d'un pod (utile pour debug)
kubectl describe pod <pod-name> -n lab-k8s

# Voir les événements récents du namespace
kubectl get events -n lab-k8s --sort-by='.lastTimestamp'

# Forcer un redémarrage (Rolling Restart)
kubectl rollout restart deployment/demo-k8s-deployment -n lab-k8s

# Scaler manuellement le nombre de répliques
kubectl scale deployment/demo-k8s-deployment -n lab-k8s --replicas=3
```

### Gestion de Minikube
```bash
minikube ip             # Adresse IP du cluster
minikube dashboard      # Ouvrir l'interface web de gestion
minikube image ls       # Lister les images Docker dans le cluster
minikube stop           # Arrêter le cluster (sans supprimer)
minikube delete         # Supprimer complètement le cluster
```

### Problèmes Courants
*   **CrashLoopBackOff** : L'application démarre et plante immédiatement. Vérifiez les logs avec `kubectl logs`.
*   **ImagePullBackOff** : Kubernetes ne trouve pas l'image. Assurez-vous d'avoir exécuté `minikube image load demo-k8s:1.0.0` ou que le `imagePullPolicy` est correct pour les images locales.

---

## 🧹 Nettoyage

Pour supprimer toutes les ressources créées lors de ce tutoriel :

```bash
# Suppression des objets Kubernetes
kubectl delete -f k8s/service.yaml
kubectl delete -f k8s/deployment.yaml
kubectl delete -f k8s/configmap.yaml
kubectl delete namespace lab-k8s

# Arrêt de Minikube
minikube stop
```