# Hakim Samaï — Portfolio Cybersécurité

Consultant / Analyste **Cyberdéfense & GRC** junior. Deux volets complémentaires : la **défense opérationnelle** (surveillance, détection, réponse aux menaces) et la **gouvernance des risques** (analyse, conformité, documentation).

---

## 🛡️ Samaritan — Pare-feu VPN anti-tracking (Android, sans root)

**Le projet** : une application Android de protection réseau qui agit comme un pare-feu VPN personnel. Elle filtre en temps réel chaque requête DNS et TLS des applications, bloque les domaines publicitaires, de tracking et malveillants, et camoufle l'activité réseau pour empêcher le profilage.

**Stack technique** : frontend (React) développé avec **Replit AI**, backend natif (Java/Android) et chaîne de compilation avec **DeepSeek AI**.

**Architecture et planification de l'anonymisation par randomisation** : mise en place de méthodologie R&D d'hypothèse, essai et conception de dispositifs.

Ce projet couvre directement les **deux volets du profil** : la défense opérationnelle et la gouvernance des risques.

### Défense opérationnelle (Run)

| Capacité | Rôle défensif |
|---|---|
| **Filtrage DNS** | Bloque une liste de 4,3 millions de domaines (pubs, trackers, malwares, phishing) en renvoyant une réponse « leurre ». |
| **Blocage SNI / TLS** | Deuxième ligne de défense : coupure de la connexion au niveau du nom de domaine TLS, y compris contre les contournements (DNS chiffré, adresses IP directes). |
| **Détection comportementale** | "Apprentissage" en continu des domaines qui se comportent comme des trackers, blocage automatique. Pas d'algorithmes mais un simple arbre décisionnel. |
| **Camouflage réseau** | Perturbation et randomisation des empreintes TLS et absorption des connexions suspectes pour rendre le profilage quasi impossible. |
| **Surveillance en temps réel** | Classe chaque domaine (publicité, tracking, social…) et journalise les blocages. |

### Autres fonctionnalités

**Tunnel & réseau**
- Résolveur DNS stabilisé : DNS de l'opérateur d'abord, puis d'autres DNS publics de secours.
- Réinitialisation réseau en un geste (cache DNS vidé, flux TCP fermés).
- Modification légitime du cheminement des connexions TCP (casse la corrélation des longues sessions).
- Modification légitime du ClientHello TLS (perturbe l'analyse de trafic).

**Anti-tracking**
- Registre auto-appris : alimentation d'un registre de quelle application contacte quels domaines bloqués.
- Absorption des trackers pixels de suivi (petites images invisibles).
- Inspection CNAME : détecte les chaînes de redirection cachées.
- Tickets de session TLS surveillés (réutilisation anormale signalée).
- Inspection des certificats : signale les certificats anormaux.
- Empreinte TLS perturbée.
- Randomiseur temporel des connectivités utilisateur.
- Fenêtres TCP forgées (complique l'identification de l'appareil).

**Blocage des pubs**
- Option « Récompense sans vidéo » : les pubs fallback se chargent, les vidéos ne jouent pas.
- Contrôle des domaines : légitimez ou bloquez un domaine, vos choix priment.
- Cercles de confiance (C1/C2/C3) par application.
- Protections anti-bot (DataDome, hCaptcha, Arkose…).

**Défense du terminal**
- Anti-superposition : détecte les fenêtres de hameçonnage dessinées par-dessus vos applications.
- Scanner de malwares : analyse les fichiers par empreinte.
- perturbation caméra / micro à la demande de l'utilisateur.
- Surface d'attaque : liste les applications en écoute.
- Radar loopback : surveille les connexions internes.
- Brouillage BLE : inonde de fausses balises Bluetooth pour brouiller le suivi.
- Position GPS fictive pour les applications non autorisées.
- Ancre d'origine : garde une image de référence de l'application.
- Auto-vérification : contrôle l'intégrité de l'application.
- Journal des événements.


<img src="images/samaritan-accueil.png" alt="Samaritan — accueil" width="250">   <img src="images/samaritan-parefeu.png" alt="Samaritan — pare-feu" width="250">   <img src="images/samaritan-surveillance.png" alt="Samaritan — surveillance" width="250">

### Investigation & analyse

Pour construire et affiner ce pare-feu, j'ai appliqué une démarche d'investigation sur des applications réelles :

- **Capture de trafic réseau** : observation DNS / SNI en conditions réelles pour identifier les domaines de tracking et les faux positifs.
- **Analyse de la blocklist** : parcours binaire d'une liste de 4,3 M de domaines pour repérer les services légitimes bloqués à tort.
- **Rétro-ingénierie d'APK** : extraction et analyse d'applications Android (fichiers DEX et métadonnées Unity) pour cartographier les SDK publicitaires et les mécanismes de récompense.
> Cette démarche illustre la boucle complète : **surveiller → détecter → analyser → corriger**.

### GRC — Gouvernance, Risques, Conformité

Le développement de Samaritan a aussi comporté un volet gouvernance :

- **Analyse de risques** : arbitrage documenté entre confidentialité (blocage) et fonctionnement des applications (faux positifs), avec traçabilité de chaque décision.
- **Documentation** : projet documenté (LaTeX), couvrant l'architecture, les modules et les choix techniques.
- **Protection des données** : réflexion sur l'identifiant publicitaire, le consentement RGPD et la minimisation des données collectées.

---

## 🎓 Projet réalisé pour la validation du diplôme post-certification Consultant Cybersécurité

Sécurisation d'un **SMSI** (Système de Management de la Sécurité de l'Information, approche EBIOS RM) et mise en place de politique de sécurité avec maintien des dispositifs et conditions installées.

📄 [Consulter le projet (PDF)](soutenance/Securisation-SMSI-Med.pdf)

---

## 🎮 Neuro-Architects — Jeu Android pour les personnes TDAH

Développement d'un jeu Android où un constructeur explore le cerveau d'un adolescent TDAH et construit des « autoroutes » pour relier des zones qui communiquent mal.

![Neuro-Architects — ADHD Game](images/Neuro-Architects.png)

---

## 📬 Contact

- Email : *[hakim.samai@outlook.fr]*
