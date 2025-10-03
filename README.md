# RideConnect-api

## 🎯 Objectif du repo
Ce dépôt contient le backend API de l’application **RideConnect** — service RESTful développé avec Python Flask, Qui est une plateforme de mise en relation pour trajets collaboratifs.  
L’API gère l’authentification, la gestion des trajets, les paiements, les profils utilisateurs, le reporting, et les tableaux de bord entreprise.

---

## 🚀 Installation & Lancement

### **1. Cloner le repo**
```bash
git clone https://github.com/KaynorStudio/RideConnect-api.git
cd RideConnect-api
```

### **2. Créer un environnement virtuel**
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
```

### **3. Installer les dépendances**
```bash
pip install -r requirements.txt
```

### 4. Lancer l’API
```bash
flask run
python app.py
python3 app.py
```

---

## 📌 Endpoints disponibles

Voici quelques exemples d’endpoints :

| Endpoint             | Méthode | Description                               |
|----------------------|---------|-------------------------------------------|
| `/api/auth/login`    | POST    | Authentification utilisateur              |
| `/api/auth/register` | POST    | Inscription utilisateur                   |
| `/api/trajets`       | GET     | Lister les trajets disponibles            |
| `/api/trajets`       | POST    | Publier un nouveau trajet                 |
| `/api/payments`      | POST    | Effectuer un paiement                     |

*(Documentation complète dans `/docs`)*

---

## 🛠 Technologies utilisées

- Python 3.10+
- Flask 3.x
- Flask-RESTful
- Flask-JWT-Extended
- Flask-SQLAlchemy
- Flask-Cors
- PostgreSQL
- Docker (optionnel)

---

## 📂 Structure du projet
```
RideConnect-api/
│
├── app.py
├── requirements.txt
├── README.md
├── /docs
├── /api
│   ├── __init__.py
│   ├── routes.py
│   ├── models.py
│   ├── controllers.py
├── /config
├── /helpers
└── /migrations
```

---

## 📜 requirements.txt (exemple)
```
Flask==3.0.0
Flask-RESTful==0.3.10
Flask-JWT-Extended==4.6.0
Flask-SQLAlchemy==3.1.1
Flask-Cors==4.0.0
bcrypt==4.1.2
PyJWT==2.8.0
psycopg2-binary==2.9.7
python-dotenv==1.0.0
```

---

## ⚙️ Bonnes pratiques

- Ajouter un fichier `.gitignore` adapté à Python/Flask (`__pycache__/`, `venv/`, `.env`, etc.).
- Créer un fichier `.env.example` pour les variables d’environnement.
- Documenter les endpoints dans `/docs`.
- Ajouter un dossier `/tests` pour tests unitaires.
- Versionner les migrations avec Flask-Migrate.
- Suivre les bonnes pratiques REST pour l’API.

---

## 🔒 Sécurité

- Authentification JWT/OAuth2
- SSL/TLS
- Hashage des mots de passe avec bcrypt
- Validation et sanitation des entrées
- Sauvegardes régulières des données

---

## ⚖ Licence
Ce projet est sous licence **Apache 2.0**. Voir le fichier LICENSE.

---

## 📚 Documentation Technique
Voir le dossier `/docs` pour :
- Spécifications fonctionnelles
- Diagrammes API
- Modèle de données (MCD)
- Documentation endpoints

---

## 📞 Contact Technique
[KaynorStudio] – [KaynorStudio@Stratos.com] – [Téléphone]

© 2025 RideConnect – Tous droits réservés
