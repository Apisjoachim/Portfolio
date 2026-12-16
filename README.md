# Hakim Samaï — Portfolio Cybersécurité

Consultant / Analyste **Cyberdéfense & GRC** junior. Deux volets complémentaires : la **défense opérationnelle** (surveillance, détection, réponse aux menaces) et la **gouvernance des risques** (analyse, conformité, documentation).

---

## 🛡️ Samaritan — Pare-feu VPN anti-tracking (Android, sans root)

**Le projet** : une application Android de protection réseau qui agit comme un pare-feu VPN personnel. Elle filtre en temps réel chaque requête DNS et TLS des applications, bloque les domaines publicitaires, de tracking et malveillants, et camoufle l'activité réseau pour empêcher le profilage.

**Stack technique** : frontend (React) développé avec **Replit AI**, backend natif (Java/Android) et chaîne de compilation avec **DeepSeek AI**.

Ce projet couvre directement les **deux volets du poste** : la défense opérationnelle et la gouvernance des risques.

### Défense opérationnelle (Run)

| Capacité | Rôle défensif |
|---|---|
| **Filtrage DNS** | Bloque une liste de 4,3 millions de domaines (pubs, trackers, malwares, phishing) en renvoyant une réponse « leurre ». |
| **Blocage SNI / TLS** | Deuxième ligne de défense : coupe la connexion au niveau du nom de domaine TLS, y compris contre les contournements (DNS chiffré, adresses IP directes). |
| **Détection comportementale** | Apprend en continu les domaines qui se comportent comme des trackers et les bloque automatiquement. |
| **Camouflage réseau** | Perturbe les empreintes TLS et absorbe les connexions suspectes pour rendre le profilage difficile. |
| **Surveillance en temps réel** | Classe chaque domaine (publicité, tracking, social…) et journalise les blocages. |

![Samaritan — accueil](images/samaritan-accueil.png)
![Samaritan — pare-feu](images/samaritan-parefeu.png)
![Samaritan — surveillance](images/samaritan-surveillance.png)

### Investigation & analyse

Pour construire et affiner ce pare-feu, j'ai appliqué une démarche d'investigation sur des applications réelles :

- **Rétro-ingénierie d'APK** : extraction et analyse d'applications Android (fichiers DEX et métadonnées Unity) pour cartographier les SDK publicitaires et les mécanismes de récompense.
- **Capture de trafic réseau** : observation DNS / SNI en conditions réelles pour identifier les domaines de tracking et les faux positifs.
- **Analyse de la blocklist** : parcours binaire de la liste de 4,3 M de domaines pour repérer les services légitimes bloqués à tort.

> Cette démarche illustre la boucle complète : **surveiller → détecter → analyser → corriger**.

### GRC — Gouvernance, Risques, Conformité

Le développement de Samaritan a aussi comporté un volet gouvernance :

- **Analyse de risques** : arbitrage documenté entre confidentialité (blocage) et fonctionnement des applications (faux positifs), avec traçabilité de chaque décision.
- **Documentation** : projet documenté sur plus de 30 pages (LaTeX), couvrant l'architecture, les modules et les choix techniques.
- **Protection des données** : réflexion sur l'identifiant publicitaire, le consentement RGPD et la minimisation des données collectées.

---

## 🎓 Soutenance — Sécurisation du SMSI

Soutenance portant sur la sécurisation d'un **SMSI** (Système de Management de la Sécurité de l'Information, approche ISO 27001).

📄 [Consulter la soutenance (PDF)](soutenance/Securisation-SMSI-Med.pdf)

---

## 🎮 Neuro-Architecte — Jeu Android pour les personnes TDAH

Développement d'un jeu Android où un constructeur explore le cerveau d'un adolescent TDAH et construit des « autoroutes » pour relier des zones qui communiquent mal.

---

## 📬 Contact

- Email : *[hakim.samai@outlook.fr]*
