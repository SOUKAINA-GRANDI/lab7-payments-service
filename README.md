# Payments Service

Microservice de paiement pour les commandes, développé avec FastAPI et SQLite.

Il gère uniquement les données de paiement. Les montants et les statuts des commandes sont récupérés depuis le service Orders.

## Architecture

- FastAPI (Python) sur le port `8085`
- SQLite (fichier `data/payments.db`)
- Appel HTTP au service Orders (`ORDERS_URL`)
- Événements RabbitMQ et Kafka (publication après commit)
- Conteneur Docker : `grandisoukaina/payments-service:1.0`

## Arborescence

```text
lab7-payments-service/
├── k8s/
│   └── payments-service/
│       ├── deployment.yaml
│       ├── service.yaml
│       ├── nginx.conf
│       ├── nginx-deployment.yaml
│       └── nginx-service.yaml
├── msoa-backend/
│   └── payments-service/
├── deploy/
│   └── infra.yaml
└── README.md
```

## Endpoints

| Méthode | URL | Description |
|---|---|---|
| POST | `/api/payments` | Payer une commande |
| GET | `/api/payments/order/{orderId}` | Récupérer le paiement d'une commande |
| GET | `/api/payments` | Liste des paiements |
| GET | `/health` | Vérifier l'état du service |

### Méthodes de paiement

- `CARD` : méthode par défaut.
- `CASH` : paiement en espèces.
- `TEST_DECLINE` : simuler un paiement refusé.
- `TEST_TIMEOUT` : simuler un dépassement de délai.

Le montant n'est jamais envoyé par le client. Il est récupéré directement depuis le service Orders.

### Codes de réponse HTTP

| Code | Description |
|---|---|
| `201` | Paiement réussi |
| `402` | Paiement refusé |
| `404` | Commande inconnue |
| `409` | Commande déjà payée |
| `422` | Corps de requête invalide |
| `503` | Fournisseur de paiement ou service Orders indisponible |

## Variables d'environnement

| Variable | Valeur par défaut |
|---|---|
| `ORDERS_URL` | `http://localhost:8084` |
| `DATABASE_URL` | `sqlite:///./data/payments.db` |
| `RABBITMQ_URL` | `amqp://guest:guest@rabbitmq:5672/` |
| `KAFKA_BOOTSTRAP` | `localhost:9092` |
| `KAFKA_ENABLED` | `true` |

## Lancement local

```cmd
cd msoa-backend\payments-service

python -m venv venv

venv\Scripts\activate

pip install -r requirements.txt

python -m uvicorn app.main:app --port 8085
```

### Serveur Mock Orders

Pour effectuer des tests sans démarrer le véritable service Orders, lancer le serveur mock dans un autre terminal :

```cmd
venv\Scripts\python.exe -m uvicorn fake_orders:app --host 0.0.0.0 --port 8084
```

### Documentation Swagger

Une fois le service démarré, accéder à :

`http://localhost:8085/docs`

## Déploiement Kubernetes

Exécuter les commandes suivantes depuis le répertoire racine du projet :

```cmd
kubectl apply -f deploy\infra.yaml

kubectl apply -f k8s\payments-service\deployment.yaml

kubectl apply -f k8s\payments-service\service.yaml

kubectl create configmap nginx-conf --from-file=k8s\payments-service\nginx.conf

kubectl apply -f k8s\payments-service\nginx-deployment.yaml

kubectl apply -f k8s\payments-service\nginx-service.yaml
```

### Accès au service via NGINX

`http://localhost:30085/health`

## Tests

Pour exécuter les tests automatisés :

```cmd
cd msoa-backend\payments-service

python -m pytest -q
```

## Gestion des données

Chaque replica Kubernetes possède son propre fichier SQLite dans un volume `emptyDir`.

Les données ne sont donc pas partagées entre les différents replicas.
