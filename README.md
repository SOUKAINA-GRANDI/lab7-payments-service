# Lab 7 - Payments Service

**1. Remplace `README.md` par ce texte général :**

```markdown
# Payments Service

Microservice de paiement pour les commandes. Il est construit avec FastAPI et SQLite.
Il gere uniquement les donnees de paiement. Les montants et statuts des commandes sont lus depuis le service Orders.

## Architecture

- FastAPI (Python) sur le port 8085
- SQLite (fichier `data/payments.db`)
- Appel HTTP au service Orders (`ORDERS_URL`)
- Evenements RabbitMQ et Kafka (publication apres commit)
- Conteneur Docker : `grandisoukaina/payments-service:1.0`

## Arborescence

```
lab7-payments-service/
├── k8s/payments-service/        # manifestes Kubernetes (Lab 7)
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── nginx.conf
│   ├── nginx-deployment.yaml
│   ├── nginx-service.yaml
│   └── tests/                   # card.json, decline.json, timeout.json
├── msoa-backend/payments-service/  # code du service
├── deploy/infra.yaml            # mysql, rabbitmq, kafka
├── docs/                        # rapport et captures du Lab 7
└── README.md
```

## Endpoints

| Methode | URL | Description |
|---|---|---|
| POST | `/api/payments` | Payer une commande, corps `{ "orderId": "...", "method": "CARD" }` |
| GET | `/api/payments/order/{orderId}` | Paiement d'une commande (404 si aucun) |
| GET | `/api/payments` | Liste des paiements |
| GET | `/health` | Sante du service |

Methodes : `CARD` (defaut), `CASH`, `TEST_DECLINE` et `TEST_TIMEOUT` pour les scenarios d'echec.
Le montant n'est jamais envoye par le client : il est lu depuis Orders.

Codes : 201 succes, 402 refuse, 404 commande inconnue, 409 commande deja payee, 422 corps invalide, 503 fournisseur ou Orders indisponible.

## Variables d'environnement

| Variable | Defaut |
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

Pour les tests manuels sans le service Orders, lancer le mock :

```cmd
venv\Scripts\python.exe -m uvicorn fake_orders:app --host 0.0.0.0 --port 8084
```

Swagger : http://localhost:8085/docs

## Deploiement Kubernetes (Lab 7)

```cmd
kubectl apply -f deploy\infra.yaml
kubectl apply -f k8s\payments-service\deployment.yaml
kubectl apply -f k8s\payments-service\service.yaml
kubectl create configmap nginx-conf --from-file=k8s\payments-service\nginx.conf
kubectl apply -f k8s\payments-service\nginx-deployment.yaml
kubectl apply -f k8s\payments-service\nginx-service.yaml
```

Acces NGINX : http://localhost:30085/health
Le rapport complet (Q2g, Q3e, Q5, Q7) et les captures sont dans [docs/RAPPORT-LAB7.md](docs/RAPPORT-LAB7.md).

## Tests

```cmd
cd msoa-backend\payments-service
python -m pytest -q
```

## Remarque sur les donnees

Chaque replica Kubernetes a son propre fichier SQLite dans un volume `emptyDir`, non partage entre replicas.
```

**2. Crée `docs/RAPPORT-LAB7.md`** avec le contenu du rapport que je t'ai donné au message précédent (Q2g, Q3e, Q5a-b, Q7c-e, remarque SQLite). Ajoute les captures dans `docs\captures\`.

**3. Commit et push :**

```cmd
mkdir docs\captures
git add README.md docs
git status
git commit -m "docs: general README and Lab 7 report"
git push origin main
```
