# MCP Magistrat Civil

Serveurs MCP (Model Context Protocol) et compétences juridiques pour accéder aux bases juridiques françaises et structurer le travail d'un magistrat civil. Le dépôt s'installe d'un coup comme plugin Claude Code, ou à la main dans Claude Desktop.

Ce projet permet à Claude d'accéder à :
- **Judilibre** : jurisprudence de la Cour de cassation et des juridictions du fond
- **Légifrance** : codes, lois, décrets et Journal officiel, y compris la version d'un article à une date donnée

Et de suivre trois méthodes :
- **Raisonnement juridique** : méthodologie du syllogisme judiciaire selon les fiches de l'ENM et de la Cour de cassation
- **Chronologie jurisprudentielle** : évolution dans le temps de la réponse à une question de droit (revirements, précisions, interventions du législateur, versions et renumérotations des textes, droit applicable à une date)
- **Détection des divergences** : divergences de jurisprudence entre chambres de la Cour de cassation, résistance des cours d'appel et divergences entre cours d'appel, avec un rapport vérifiable décision par décision

## Structure du dépôt

```
mcp-magistrat-civil/
├── .claude-plugin/
│   ├── plugin.json                 # Manifeste du plugin magistrat-civil
│   └── marketplace.json            # Catalogue de plugins (ce dépôt)
├── .mcp.json                       # Lancement des serveurs par le plugin
├── servers/
│   ├── judilibre_mcp_server.py     # Serveur MCP Judilibre
│   └── legifrance_mcp_server.py    # Serveur MCP Légifrance
├── skills/
│   ├── raisonnement-juridique/
│   │   ├── SKILL.md                # Compétence principale
│   │   └── references/             # Fichiers de référence détaillés
│   │       ├── hierarchie-decisions.md
│   │       ├── syllogisme-juridique.md
│   │       ├── office-du-juge.md
│   │       ├── structure-jugement.md
│   │       └── exemples-motivations.md
│   ├── chronologie-jurisprudentielle/
│   │   ├── SKILL.md
│   │   └── references/
│   │       └── cas-ecole.md
│   └── detection-divergences/
│       ├── SKILL.md
│       └── references/
│           └── cas-ecole.md
├── requirements.txt
├── .env.example
├── LICENSE
└── README.md
```

## Obtenir les identifiants API

Les deux serveurs passent par [PISTE](https://piste.gouv.fr/), le portail des API de l'État.

**Judilibre** (obligatoire) :
1. Créer un compte sur [PISTE](https://piste.gouv.fr/)
2. Créer une application
3. S'abonner à l'API « Judilibre »
4. Récupérer le `api_key`

**Légifrance** (obligatoire) :
1. Créer un compte sur [PISTE](https://piste.gouv.fr/)
2. Créer une application
3. S'abonner à l'API « Légifrance »
4. Récupérer le `client_id` et le `client_secret`

## Installation comme plugin Claude Code (recommandé)

Le plugin `magistrat-civil` réunit les deux serveurs et les trois compétences.

### 1. Installer les dépendances Python

Le plugin lance les serveurs avec la commande `python` du PATH. Installer les dépendances dans cet interpréteur :

```bash
pip install -r requirements.txt
```

(`requirements.txt` est à la racine du dépôt.)

### 2. Ajouter le catalogue et installer le plugin

Dans Claude Code :

```
/plugin marketplace add mauryaland/mcp-magistrat-civil
/plugin install magistrat-civil@mcp-magistrat-civil
```

Ou depuis un clone local, par exemple pour tester une modification :

```
/plugin marketplace add ./mcp-magistrat-civil
/plugin install magistrat-civil@mcp-magistrat-civil
```

Les mêmes commandes existent hors session : `claude plugin marketplace add …` et `claude plugin install …`.

### 3. Saisir les identifiants

À l'activation, Claude Code demande la clé Judilibre, le client ID et le client secret PISTE. Ils sont rangés dans le trousseau du système et transmis aux serveurs : le fichier `.env` n'est pas utilisé dans ce mode.

Les compétences apparaissent avec le préfixe du plugin : `magistrat-civil:raisonnement-juridique`, `magistrat-civil:chronologie-jurisprudentielle`, `magistrat-civil:detection-divergences`.

## Installation manuelle (Claude Desktop)

Le plugin sert Claude Code (terminal, ou mode Code de l'application). Pour le chat de Claude Desktop, installer les serveurs et les compétences séparément.

### 1. Cloner le dépôt

```bash
git clone https://github.com/mauryaland/mcp-magistrat-civil.git
cd mcp-magistrat-civil
```

### 2. Créer un environnement virtuel (recommandé)

```bash
python -m venv venv
source venv/bin/activate  # Linux/macOS
# ou
.\venv\Scripts\activate   # Windows
```

### 3. Installer les dépendances

```bash
pip install -r requirements.txt
```

### 4. Configurer les variables d'environnement

Copier le fichier d'exemple et le compléter :

```bash
cp .env.example .env
```

Éditer `.env` avec vos identifiants :

```env
# Judilibre (obligatoire)
JUDILIBRE_API_KEY=votre_cle_api_judilibre

# Légifrance (obligatoire)
PISTE_CLIENT_ID=votre_client_id
PISTE_CLIENT_SECRET=votre_client_secret
```

### 5. Déclarer les serveurs dans Claude Desktop

Ajouter dans le fichier de configuration de Claude Desktop :

- **macOS** : `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows** : `%APPDATA%\Claude\claude_desktop_config.json`
- **Linux** : `~/.config/Claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "judilibre": {
      "command": "python",
      "args": ["/chemin/absolu/vers/mcp-magistrat-civil/servers/judilibre_mcp_server.py"],
      "env": {
        "JUDILIBRE_API_KEY": "votre_cle_api"
      }
    },
    "legifrance": {
      "command": "python",
      "args": ["/chemin/absolu/vers/mcp-magistrat-civil/servers/legifrance_mcp_server.py"],
      "env": {
        "PISTE_CLIENT_ID": "votre_client_id",
        "PISTE_CLIENT_SECRET": "votre_client_secret"
      }
    }
  }
}
```

Avec un environnement virtuel, remplacer `python` par le chemin de son interpréteur (par exemple `/chemin/absolu/vers/mcp-magistrat-civil/venv/bin/python`).

### 6. Importer les compétences

Pour chaque compétence (`raisonnement-juridique`, `chronologie-jurisprudentielle`, `detection-divergences`) :

1. Créer un fichier .zip du contenu de `skills/<nom-de-la-compétence>/`
2. Importer la compétence dans l'onglet Capacités des paramètres de Claude

## Les compétences

| Compétence | À quoi elle sert | Elle s'appuie sur |
|---|---|---|
| `raisonnement-juridique` | Analyser un litige civil comme un magistrat : questions de droit, qualification, syllogisme (majeure, mineure, conclusion), motivation, hiérarchie des décisions, version du texte applicable à la date des faits | Judilibre, Légifrance |
| `chronologie-jurisprudentielle` | Reconstituer l'évolution de la réponse à une question de droit : origine, confirmations, précisions, exceptions, revirements, divergences entre chambres, interventions du législateur et des juridictions européennes, textes renumérotés ; dire le droit positif et le droit applicable à une date ; relire une chronologie existante | `raisonnement-juridique`, Judilibre, Légifrance (`recuperer_article_a_date`) |
| `detection-divergences` | Chercher et qualifier les divergences de jurisprudence : entre chambres de la Cour de cassation (déclarée, implicite, potentielle, apparente, résolue), résistance des cours d'appel à une solution de la Cour, divergences ouvertes entre cours d'appel ; rendre un rapport traçable (requêtes exactes, décisions lues, citations littérales) | `raisonnement-juridique`, `chronologie-jurisprudentielle`, Judilibre, Légifrance |

Les trois compétences partagent une même discipline : lire chaque décision en entier avant de la citer, ne mettre entre guillemets que du texte récupéré, lier chaque source, citer un article dans sa version à la date pertinente.

## Outils MCP disponibles

### Judilibre (jurisprudence)

| Outil | Description |
|-------|-------------|
| `judilibre_search` | Rechercher des décisions par mots-clés, chambre, juridiction, date, publication |
| `judilibre_get_decision` | Récupérer le texte intégral d'une décision par son ID |
| `judilibre_export` | Lister des décisions par filtres seuls, sans requête (par exemple tous les arrêts de chambre mixte d'une période) |
| `judilibre_get_taxonomy` | Obtenir les listes de référence (chambres, solutions, formations, publications) |
| `judilibre_get_stats` | Statistiques sur la base de données |

### Légifrance (textes légaux)

| Outil | Description |
|-------|-------------|
| `rechercher_code` | Rechercher dans les codes (Code civil, Code du travail...), à une date donnée avec `date_version` |
| `rechercher_dans_texte_legal` | Rechercher dans les lois et décrets |
| `recherche_journal_officiel` | Rechercher dans le JORF |
| `recuperer_article` | Récupérer le texte intégral d'un article par son ID LEGIARTI |
| `recuperer_article_a_date` | Récupérer la version d'un article applicable à une date (faits, contrat, arrêt) et la frise de toutes ses versions, avec le nouveau numéro si l'article a été renuméroté |
| `recuperer_texte_a_date` | Lire une loi ou un décret (LEGITEXT) dans sa version à une date, ou un seul de ses articles |
| `recuperer_concordances_article` | Retrouver les anciens et nouveaux numéros d'un article (par exemple 1382 devenu 1240 du Code civil) |

## Exemples d'utilisation

### Raisonnement juridique

```
Utilise la compétence raisonnement-juridique pour traiter le sujet suivant : 
Le caractère utile des diligences interruptives de péremption au sens du code de procédure civile.
```

```
Utilise la capacité raisonnement juridique pour traiter le sujet suivant : 
Quelle est la portée de la suspension des droits de visite et d'hébergement d'un enfant qui résulte d'une mesure de sûreté ? Cette suspension est elle uniquement applicable en cas de décision antérieure du juge aux affaires familiales ou s'applique t elle aussi en l'absence de toute décision du JAF. 
Question complémentaire à cette recherche: la source des droits de visite et d'hébergement est elle l'autorité parentale elle-même ?
```

### Chronologie jurisprudentielle

```
Utilise la compétence chronologie-jurisprudentielle : une association sportive répond-elle, sur le fondement de l'article 1242, alinéa 1er, du code civil (ancien art. 1384, al. 1er), des dommages causés par ses membres au cours d'une compétition, et faut-il établir une faute du membre ? Retrace l'évolution de la jurisprudence et dis quel était le droit applicable au 1er janvier 2005.
```

### Détection des divergences

```
Utilise la compétence detection-divergences : fais le point sur les divergences entre chambres de la Cour de cassation tranchées depuis 2024 et sur les renvois en chambre mixte ou en assemblée plénière encore pendants.
```

```
Utilise la compétence detection-divergences : des cours d'appel continuent-elles de faire courir la prescription de l'action en nullité d'un contrat conclu hors établissement dès sa signature, malgré Civ. 1re, 17 juin 2026, n° 25-14.777 ? Donne les requêtes utilisées et les décisions de chaque camp.
```

## Complément facultatif : LibreJustice

Le plugin [LibreJustice](https://github.com/librejustice/librejustice) (Apache-2.0) apporte un moteur de recherche libre sur la jurisprudence et sur les textes à toute date, accessible aussi depuis claude.ai, ainsi que ses compétences `recherche-jurisprudence` et `recherche-normes`, dont s'inspire la discipline de citation des compétences de ce dépôt. Les compétences de ce dépôt fonctionnent sans lui ; quand il est installé, `chronologie-jurisprudentielle` et `detection-divergences` savent aussi s'en servir, par exemple quand les serveurs de ce dépôt ne tournent pas.

```
/plugin marketplace add librejustice/librejustice
/plugin install librejustice@librejustice
```

## Remerciements

- [Cour de cassation](https://www.courdecassation.fr/) pour l'API Judilibre
- [DILA](https://www.dila.premier-ministre.gouv.fr/) pour l'API Légifrance
- [École nationale de la magistrature](https://www.enm.justice.fr/) pour les fiches méthodologiques
- [LibreJustice](https://github.com/librejustice/librejustice) pour ses compétences de recherche, dont s'inspire la discipline de citation
- C. Bouix, « Les divergences de jurisprudence au sein de la Cour de cassation. Réflexion à l'aune de la réforme de la motivation des arrêts », in *Mélanges en l'honneur de Pascal Ancel*, Larcier, 2021 ([HAL hal-04408335](https://hal.science/hal-04408335)), dont `detection-divergences` tire plusieurs leçons

## Licence

MIT License - voir [LICENSE](LICENSE)

## Auteur

Amaury Fouret

---

*Ce projet n'est pas une publication officielle de la Cour de cassation. Il s'agit d'un outil personnel destiné à faciliter l'accès aux ressources juridiques françaises via Claude.*
