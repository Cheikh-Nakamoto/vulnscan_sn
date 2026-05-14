<div align="center">

# VulnScan-SN

**Scanner de vulnérabilités open source, conçu pour les réalités du Sénégal et de l'Afrique de l'Ouest.**

*Léger · Offline-capable · Rapports en français · Conformité CDP*

[![Build Status](https://img.shields.io/github/actions/workflow/status/vulnscan-sn/vulnscan-sn/ci.yml?branch=main&style=flat-square)](https://github.com/vulnscan-sn/vulnscan-sn/actions)
[![Latest Release](https://img.shields.io/github/v/release/vulnscan-sn/vulnscan-sn?style=flat-square)](https://github.com/vulnscan-sn/vulnscan-sn/releases)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg?style=flat-square)](https://www.gnu.org/licenses/agpl-3.0)
[![Go Version](https://img.shields.io/github/go-mod/go-version/vulnscan-sn/vulnscan-sn?style=flat-square)](https://golang.org/)
[![Go Report Card](https://goreportcard.com/badge/github.com/vulnscan-sn/vulnscan-sn?style=flat-square)](https://goreportcard.com/report/github.com/vulnscan-sn/vulnscan-sn)
[![Contributors](https://img.shields.io/github/contributors/vulnscan-sn/vulnscan-sn?style=flat-square)](https://github.com/vulnscan-sn/vulnscan-sn/graphs/contributors)

[Documentation](./docs) · [Démarrage rapide](#démarrage-rapide) · [Architecture](#architecture) · [Contribuer](#contribuer) · [Roadmap](#roadmap)

</div>

---

## Vision

La majorité des scanners de vulnérabilités du marché (Nessus, Qualys, Rapid7) sont **conçus pour des environnements aux antipodes des réalités sénégalaises** : connectivité stable, budgets en milliers d'euros par an, dépendance au cloud, rapports en anglais, recommandations sans contexte local.

VulnScan-SN est pensé dès la conception pour :

- **Fonctionner hors-ligne** (base CVE embarquée, mise à jour mensuelle par delta)
- **Tourner sur un Raspberry Pi** déposé sur site chez le client
- **Produire des rapports en français** avec recommandations priorisées et contextualisées (loi sénégalaise 2008-12 et 2016-29, exigences CDP, conformité OHADA)
- **Rester accessible** aux PME, mairies, hôpitaux régionaux, universités, coopératives
- **Construire une souveraineté numérique** en formant un écosystème local d'experts capables d'auditer et de maintenir l'outil

> Le projet est gratuit et open source. Le modèle économique repose sur l'installation, la formation, le support et l'intégration sur mesure — pas sur la licence.

---

## Pourquoi VulnScan-SN ?

| Besoin sénégalais | Solutions existantes | VulnScan-SN |
|---|---|---|
| Bande passante limitée | Cloud uniquement, sync continue | Offline-first, sync delta mensuelle |
| Budget PME (< 500 000 FCFA/an) | 5 à 50 M FCFA/an | Gratuit, services facturés à l'usage |
| Rapports en français localisés | Anglais, sans contexte local | Français, références aux lois SN/UEMOA |
| Déploiement sur Pi | Serveur dédié requis | Binaire 30 Mo, ARM64 supporté |
| Conformité CDP | Non couvert | Module d'export pour déclarations CDP |
| Souveraineté des données | Données envoyées hors du pays | Tout reste sur l'infra du client |

---

## Fonctionnalités

### Scan réseau

- Découverte d'hôtes (ICMP, ARP, TCP SYN)
- Scan de ports TCP/UDP avec détection de versions
- Identification des services et OS fingerprinting
- Corrélation automatique avec la base CVE embarquée

### Test de mots de passe

- Test des credentials par défaut sur SSH, RDP, SMB, FTP, Telnet, MySQL, PostgreSQL
- Dictionnaire de mots de passe contextualisés (mots wolof, dates locales, patterns courants au Sénégal)
- Détection des comptes sans mot de passe
- **Respect strict du scope autorisé** : refus de scanner toute cible non explicitement déclarée

### Audit web

- Analyse des en-têtes de sécurité HTTP (CSP, HSTS, X-Frame-Options...)
- Vérification de la configuration TLS/SSL (versions, suites cryptographiques, certificats)
- Détection des technologies utilisées (CMS, frameworks, versions obsolètes)
- Scan des formulaires non sécurisés (HTTP, absence de CSRF token)
- Audit des enregistrements DNS de sécurité (SPF, DKIM, DMARC)

### Rapports

- Export PDF en français, prêt à présenter au client
- Priorisation CVSS + criticité métier (un RCE sur le serveur de paie n'est pas un RCE sur un poste de test)
- Recommandations actionnables avec exemples de configuration
- Référence aux articles de la loi 2008-12 (cybercriminalité) et 2016-29 (données personnelles) pertinents
- Export CSV/JSON pour intégration SIEM
- Génération d'un dossier complet pour déclaration CDP en cas d'incident

---

## Démarrage rapide

### Binaire pré-compilé

```bash
# Linux x86_64
curl -L https://github.com/vulnscan-sn/vulnscan-sn/releases/latest/download/vulnscan-sn_linux_amd64.tar.gz | tar xz
sudo mv vulnscan-sn /usr/local/bin/
vulnscan-sn version
```

### Raspberry Pi (ARM64)

```bash
curl -L https://github.com/vulnscan-sn/vulnscan-sn/releases/latest/download/vulnscan-sn_linux_arm64.tar.gz | tar xz
sudo mv vulnscan-sn /usr/local/bin/
```

### Docker

```bash
docker run --rm -it \
  -v $(pwd)/data:/var/lib/vulnscan-sn \
  -p 8080:8080 \
  ghcr.io/vulnscan-sn/vulnscan-sn:latest serve
```

### Depuis les sources

Prérequis : Go ≥ 1.22, Node.js ≥ 20 (uniquement pour reconstruire le frontend)

```bash
git clone https://github.com/vulnscan-sn/vulnscan-sn.git
cd vulnscan-sn
make build              # Compile le binaire avec UI embarquée
./bin/vulnscan-sn serve
```

Puis ouvrir [http://localhost:8080](http://localhost:8080).

---

## Architecture

VulnScan-SN suit strictement les principes de **Clean Architecture** (Robert C. Martin) afin de garantir testabilité, indépendance des frameworks, et longévité du code.

### Règle de dépendance

```
┌─────────────────────────────────────────────────────────────┐
│                    Infrastructure                            │
│  (SQLite, HTTP server, SSH client, PDF, Scanner, FS, ...)   │
│                                                              │
│   ┌─────────────────────────────────────────────────────┐   │
│   │                    Adapters                          │   │
│   │   (REST handlers, CLI commands, Repositories,        │   │
│   │    Presenters, Gateways)                             │   │
│   │                                                      │   │
│   │   ┌────────────────────────────────────────────┐    │   │
│   │   │                Use Cases                    │    │   │
│   │   │   (ScanNetwork, ScanWeb, TestPasswords,    │    │   │
│   │   │    GenerateReport, UpdateCVEDatabase)       │    │   │
│   │   │                                             │    │   │
│   │   │   ┌──────────────────────────────────┐    │    │   │
│   │   │   │            Domain                 │    │    │   │
│   │   │   │  (Vulnerability, Scan, CVE,       │    │    │   │
│   │   │   │   Target, Report — entités        │    │    │   │
│   │   │   │   pures, aucune dépendance)       │    │    │   │
│   │   │   └──────────────────────────────────┘    │    │   │
│   │   └────────────────────────────────────────────┘    │   │
│   └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘

         Les dépendances ne pointent QUE vers l'intérieur.
         Le Domain ne dépend de rien. L'Infrastructure
         dépend des interfaces définies dans les couches
         intérieures (inversion de dépendance).
```

### Structure des dossiers

```
vulnscan-sn/
├── cmd/
│   └── vulnscan-sn/
│       └── main.go                    # Composition root, injection de dépendances
│
├── internal/
│   │
│   ├── domain/                        # Couche 1 — Entités & règles métier
│   │   ├── vulnerability/             # Aucune dépendance externe autorisée
│   │   │   ├── vulnerability.go       # Entité Vulnerability
│   │   │   ├── severity.go            # Value object CVSS/Criticité
│   │   │   └── errors.go
│   │   ├── scan/
│   │   │   ├── scan.go                # Agrégat Scan
│   │   │   ├── target.go              # Value object Target (IP, port, URL)
│   │   │   └── result.go
│   │   ├── cve/
│   │   │   └── cve.go                 # Entité CVE
│   │   └── report/
│   │       └── report.go
│   │
│   ├── usecase/                       # Couche 2 — Cas d'utilisation
│   │   ├── scannetwork/               # Une use case = un dossier
│   │   │   ├── usecase.go             # Interface + implémentation
│   │   │   ├── dto.go                 # Input/Output DTOs
│   │   │   └── usecase_test.go        # Tests avec mocks d'infrastructure
│   │   ├── scanweb/
│   │   ├── testpasswords/
│   │   ├── generatereport/
│   │   ├── updatecve/
│   │   └── ports/                     # Interfaces vers l'extérieur (ports)
│   │       ├── repository.go          # Interface ScanRepository, CVERepository
│   │       ├── scanner.go             # Interface NetworkScanner, WebScanner
│   │       └── notifier.go
│   │
│   ├── adapter/                       # Couche 3 — Adaptateurs interface
│   │   ├── http/                      # Driving adapters (entrée)
│   │   │   ├── handler/
│   │   │   ├── middleware/
│   │   │   ├── dto/
│   │   │   └── router.go
│   │   ├── cli/
│   │   │   ├── scan.go
│   │   │   ├── report.go
│   │   │   └── root.go
│   │   ├── persistence/               # Driven adapters (sortie) — interfaces
│   │   │   └── repository.go
│   │   └── presenter/
│   │       ├── json.go
│   │       └── pdf.go
│   │
│   └── infrastructure/                # Couche 4 — Détails techniques
│       ├── sqlite/                    # Implémentation des repositories
│       │   ├── scan_repository.go
│       │   ├── cve_repository.go
│       │   └── migrations/
│       ├── scanner/                   # Implémentation du scan réseau
│       │   ├── tcp/
│       │   ├── udp/
│       │   └── fingerprint/
│       ├── ssh/                       # Client SSH (golang.org/x/crypto/ssh)
│       ├── smb/                       # Client SMB (go-smb2)
│       ├── webclient/                 # Client HTTP pour scan web
│       │   ├── headers/
│       │   ├── tls/
│       │   └── fingerprint/
│       ├── pdf/                       # Génération PDF (maroto)
│       │   ├── generator.go
│       │   └── templates/
│       ├── server/                    # HTTP server (chi)
│       │   └── server.go
│       └── config/
│           └── config.go
│
├── pkg/                               # Bibliothèques publiques (si extraites)
│
├── web/                               # Frontend Vue.js
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.ts
│
├── data/
│   ├── cve.db                         # Base CVE embarquée
│   └── wordlists/
│       ├── common.txt
│       └── senegal-context.txt        # Mots de passe contextuels SN
│
├── deployments/
│   ├── docker/
│   │   ├── Dockerfile
│   │   └── docker-compose.yml
│   ├── raspberry-pi/
│   │   ├── install.sh
│   │   └── systemd/
│   └── kubernetes/
│
├── scripts/
│   ├── build-cve-db.sh                # Construction de la base CVE
│   └── update-cve-db.sh               # Mise à jour mensuelle
│
├── test/
│   ├── integration/
│   └── e2e/
│
├── docs/
│   ├── architecture.md
│   ├── cli.md
│   ├── api.md
│   ├── deployment-pi.md
│   └── legal-fr.md                    # Cadre légal sénégalais détaillé
│
├── configs/
│   └── vulnscan-sn.example.yaml
│
├── .github/
│   ├── workflows/
│   │   ├── ci.yml
│   │   ├── release.yml
│   │   └── cve-db-update.yml
│   └── ISSUE_TEMPLATE/
│
├── Makefile
├── go.mod
├── go.sum
├── LICENSE
├── SECURITY.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── README.md
```

### Principes appliqués

1. **Le domaine ne dépend de rien.** Aucun import de packages tiers ou d'autres couches dans `internal/domain`. Pas de tags JSON, pas d'ORM, pas de logger. Juste des entités et de la logique métier pure.

2. **Inversion de dépendance.** Les use cases définissent des **interfaces** (ports) que l'infrastructure implémente. Exemple : `usecase/ports/repository.go` définit `ScanRepository`, et `infrastructure/sqlite/scan_repository.go` l'implémente.

3. **Composition à un seul endroit.** Toute la construction de l'application (injection de dépendances) se passe dans `cmd/vulnscan-sn/main.go`. Pas de container DI magique, juste du Go explicite.

4. **Testabilité.** Chaque use case se teste avec des mocks des interfaces, sans démarrer de base de données ni de serveur HTTP. Coverage cible : ≥ 80 % sur `domain/` et `usecase/`.

5. **Frameworks remplaçables.** Passer de `chi` à `gin`, de `SQLite` à `PostgreSQL`, ou de `maroto` à `chromedp` ne doit jamais toucher au domaine ni aux use cases — seulement à l'infrastructure.

### Flux d'une requête de scan

```
HTTP Request
    │
    ▼
[adapter/http/handler]    ◄── désérialise, valide, appelle le use case
    │
    ▼
[usecase/scannetwork]     ◄── orchestre la logique applicative
    │
    ├── utilise interface ports.NetworkScanner
    │       └── implémentée par [infrastructure/scanner/tcp]
    │
    ├── utilise interface ports.CVERepository
    │       └── implémentée par [infrastructure/sqlite]
    │
    └── retourne un Result du domaine
            │
            ▼
[adapter/presenter]       ◄── formate en JSON / PDF / texte CLI
    │
    ▼
HTTP Response
```

---

## Stack technique

| Couche | Choix | Justification |
|---|---|---|
| Langage | **Go 1.22+** | Écosystème sécurité (Nuclei, Naabu...), cross-compile ARM trivial, goroutines |
| HTTP server | **chi** | Minimaliste, idiomatique, compatible `net/http`, pas de lock-in |
| CLI | **cobra** | Standard industriel (kubectl, gh, hugo) |
| Base de données | **SQLite via `modernc.org/sqlite`** | Driver pur Go, pas de CGO, cross-compile sans douleur |
| Logging | **`log/slog`** (stdlib) | Structuré, performant, dans la stdlib depuis Go 1.21 |
| Config | **viper** + variables d'environnement | Flexible, supporte YAML/env/flags |
| Génération PDF | **johnfercher/maroto v2** | Pur Go, API fluente, suffisant pour rapports d'audit |
| SSH | **`golang.org/x/crypto/ssh`** | Officiel, robuste |
| SMB | **hirochachacha/go-smb2** | Implémentation Go pure |
| Frontend | **Vue 3 + Vite + TypeScript** | Léger, courbe d'apprentissage douce, bundle compact |
| UI embed | **`embed`** (stdlib) | Frontend compilé dans le binaire Go |
| Tests | **testing** (stdlib) + **testify** | Assertions claires, mocks via interfaces |
| CI/CD | **GitHub Actions** | Tests, build multi-arch, scan de sécurité (gosec, govulncheck) |
| Conteneurisation | **Docker** (multi-stage, image distroless) | Image finale < 50 Mo |

Aucune dépendance CGO. Le binaire compile en une commande pour Linux x86_64, ARM64, ARMv7 (Raspberry Pi 3/4/5), et Windows.

---

## Utilisation

### CLI

```bash
# Scan réseau d'une plage CIDR
vulnscan-sn scan network 192.168.1.0/24 --output rapport.pdf

# Scan web d'un site
vulnscan-sn scan web https://exemple.sn --headers --tls --output rapport.pdf

# Test de mots de passe (avec autorisation écrite obligatoire)
vulnscan-sn scan passwords 192.168.1.10 --services ssh,smb --auth-file ./autorisation.pdf

# Lancer l'interface web
vulnscan-sn serve --port 8080

# Mettre à jour la base CVE (peut se faire hors ligne via fichier signé)
vulnscan-sn cve update --from ./cve-delta-2026-05.tar.gz.sig

# Voir les CVE applicables à une version de service
vulnscan-sn cve search --product openssh --version 7.4
```

### API REST

L'API REST expose les use cases via HTTP. Voir [`docs/api.md`](./docs/api.md) pour la spécification OpenAPI complète.

```bash
# Lancer un scan
curl -X POST http://localhost:8080/api/v1/scans \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "network",
    "targets": ["192.168.1.0/24"],
    "options": { "ports": "1-1024", "fingerprint": true }
  }'

# Récupérer le résultat
curl http://localhost:8080/api/v1/scans/{scan_id} -H "Authorization: Bearer $TOKEN"

# Télécharger le rapport PDF
curl http://localhost:8080/api/v1/scans/{scan_id}/report.pdf -H "Authorization: Bearer $TOKEN" -o rapport.pdf
```

### Interface web

L'interface web permet :

- Définir et lancer des scans planifiés
- Visualiser un dashboard avec criticité et tendances
- Comparer plusieurs scans (avant/après remédiation)
- Exporter les rapports en PDF/CSV/JSON
- Gérer les utilisateurs et les autorisations (RBAC)
- Générer les exports pour déclaration CDP

---

## Configuration

VulnScan-SN se configure par fichier YAML, variables d'environnement, ou flags CLI (ordre de priorité : flags > env > fichier > défauts).

```yaml
# /etc/vulnscan-sn/config.yaml
server:
  host: 0.0.0.0
  port: 8080
  tls:
    enabled: true
    cert: /etc/vulnscan-sn/tls/cert.pem
    key: /etc/vulnscan-sn/tls/key.pem

database:
  path: /var/lib/vulnscan-sn/vulnscan.db
  cve_db: /var/lib/vulnscan-sn/cve.db

scanner:
  max_concurrent_scans: 4
  rate_limit_per_second: 100   # Ajustez selon la bande passante
  timeout_seconds: 10
  respect_robots_txt: true

cve:
  update_url: https://cve.vulnscan-sn.org/delta
  update_check_interval: 720h  # 30 jours
  verify_signature: true
  public_key: /etc/vulnscan-sn/cve-pubkey.pem

reports:
  language: fr
  organization: "Mon Cabinet"
  logo: /etc/vulnscan-sn/logo.png

legal:
  require_authorization_proof: true
  audit_log_path: /var/log/vulnscan-sn/audit.log
```

---

## Base de données CVE

La base CVE est **embarquée** dans une SQLite signée et synchronisée mensuellement.

- **Source primaire** : NVD (NIST) + CVE.org
- **Sources complémentaires** : ExploitDB, GitHub Security Advisories, vendeurs (Cisco, Microsoft...)
- **Taille** : ~150 Mo compressée, ~500 Mo décompressée
- **Mise à jour** : delta mensuel signé (typiquement 5 à 15 Mo)
- **Mode offline** : récupération par USB sur site sans connectivité

Construire sa propre base depuis zéro :

```bash
make cve-db
# ou
./scripts/build-cve-db.sh --output ./data/cve.db
```

---

## Sécurité du projet

- **Politique de divulgation responsable** : voir [`SECURITY.md`](./SECURITY.md)
- Audits automatisés : `gosec`, `govulncheck`, `trivy` sur chaque PR
- Signature GPG de toutes les releases binaires
- Reproductible builds (en cours)
- Aucune télémétrie. Aucune connexion sortante en dehors des mises à jour CVE explicitement autorisées par la configuration.

---

## Cadre légal et autorisation de scan

**Scanner un réseau sans autorisation est un délit pénal au Sénégal** (loi n° 2008-11 sur la cybercriminalité, articles 431-7 et suivants).

VulnScan-SN intègre par défaut :

- Un module de **collecte d'autorisation** obligatoire avant tout scan intrusif (test de mots de passe, scan agressif)
- Un **journal d'audit immuable** des actions effectuées
- La possibilité d'exporter ce journal en cas de procédure judiciaire ou réclamation CDP

Voir [`docs/legal-fr.md`](./docs/legal-fr.md) pour le détail des obligations.

---

## Tests

```bash
make test                # Tests unitaires
make test-integration    # Tests d'intégration
make test-e2e            # Tests bout en bout
make coverage            # Génère le rapport de couverture
make lint                # golangci-lint
make security            # gosec + govulncheck
```

Couverture actuelle :

- `domain/` : 95 %
- `usecase/` : 88 %
- `adapter/` : 75 %
- `infrastructure/` : 60 %

---

## Roadmap

### v0.1 — MVP (Q3 2026)
- [x] Architecture Clean en place
- [x] Scan TCP, détection de services
- [x] Base CVE embarquée
- [ ] Génération PDF en français
- [ ] CLI complet

### v0.2 — Couverture (Q4 2026)
- [ ] Scan UDP
- [ ] Audit web (headers, TLS)
- [ ] Test de mots de passe SSH/SMB
- [ ] Interface web Vue 3

### v0.3 — Conformité (Q1 2027)
- [ ] Module CDP : génération auto des registres
- [ ] Export pour ANSSI Sénégal
- [ ] Templates de rapports sectoriels (banque, santé, mairie)

### v1.0 — Production (Q2 2027)
- [ ] Mode multi-tenant
- [ ] Planificateur de scans
- [ ] Comparaison de scans (diff)
- [ ] Tableau de bord historique
- [ ] Signature et chiffrement de bout en bout des rapports

### Modules satellites prévus
- **AwareSN** : plateforme de sensibilisation au phishing en wolof/français
- **CDP-Compliance** : outil de conformité à la loi 2016-29
- **WhatsApp Shield** : détection de phishing WhatsApp pour PME

---

## Contribuer

Toutes les contributions sont bienvenues. Voir [`CONTRIBUTING.md`](./CONTRIBUTING.md) pour le détail.

**Bon pour démarrer :**

- Issues étiquetées `good first issue` et `help wanted`
- Traduction des rapports (wolof, pulaar, sereer)
- Templates de rapports sectoriels
- Tests d'intégration sur du matériel réel

**Workflow :**

1. Fork + branche depuis `main`
2. Code + tests (couverture obligatoire pour les use cases)
3. `make lint test` doit passer
4. PR avec description claire et lien vers l'issue
5. Revue par au moins un mainteneur

**Conventions :**

- Commits : [Conventional Commits](https://www.conventionalcommits.org/)
- Code : `gofmt`, `goimports`, `golangci-lint` config dans le repo
- Architecture : toute PR qui crée une dépendance du domaine vers une couche externe sera refusée

---

## Communauté

- **Discussions** : [GitHub Discussions](https://github.com/vulnscan-sn/vulnscan-sn/discussions)
- **Slack** : `#vulnscan-sn` sur le Slack de la communauté tech sénégalaise
- **Rencontres** : meetups trimestriels à Dakar (ESP, Orange Digital Center)

---

## Licence

VulnScan-SN est distribué sous licence **GNU AGPL v3.0**. Voir [`LICENSE`](./LICENSE).

En clair : vous pouvez utiliser, modifier et distribuer le logiciel librement. Si vous proposez un service basé sur VulnScan-SN à des tiers (SaaS, MSSP), vous devez publier vos modifications sous la même licence.

Une **licence commerciale** est disponible pour les acteurs qui souhaitent intégrer VulnScan-SN dans un produit propriétaire — contactez l'équipe.

---

## Auteurs et remerciements

VulnScan-SN est porté par une communauté de développeurs et experts cyber au Sénégal et dans la diaspora.

**Mainteneurs principaux :**
- *À compléter*

**Remerciements :**
- L'équipe de ProjectDiscovery pour l'inspiration (Nuclei, Naabu)
- Le CERT Sénégal pour ses retours sur le cadre réglementaire
- L'ESP, l'ESMT et l'UCAD pour leur soutien à la formation
- Tous les contributeurs listés sur [`AUTHORS.md`](./AUTHORS.md)

---

## Soutenir le projet

- **Étoile sur GitHub** : la métrique qui pèse le plus dans l'adoption
- **Tester et remonter les bugs** sur du matériel réel
- **Sponsoriser** : voir les options sur [GitHub Sponsors](https://github.com/sponsors/vulnscan-sn)
- **Embaucher l'équipe** pour de l'installation, formation, audit, intégration sur mesure

---

<div align="center">

**Construit au Sénégal, pour le Sénégal — et pour tous ceux qui partagent les mêmes contraintes.**

[↑ Retour en haut](#vulnscan-sn)

</div>
