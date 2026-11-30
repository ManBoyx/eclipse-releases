# Journal des versions

## 5.0.3 — CLI (30 novembre 2026)
- Limites d'abonnement de Claude Code et de Codex (fenêtre de 5 heures et fenêtre hebdomadaire) dans `/usage` :
  pourcentage utilisé et remise à zéro. Claude Code : demandé à Anthropic avec sa connexion, comme son `/usage` ;
  Codex : lu dans ses journaux (valeur de la dernière utilisation).
- Le texte sélectionné à la souris est copié dans le presse-papiers (OSC 52), Eclipse captant la souris.
- Le bypass total reste actif d'un lancement à l'autre : mot de passe demandé une seule fois, `/bypass off` l'arrête.
  Toujours refusé sans bubblewrap ; le quitter redemande le mot de passe pour le réactiver.

## 5.0.2 — CLI (28 novembre 2026)
- `/voice` devient une dictée : tu parles, le texte s'écrit dans la saisie, transcrit par OpenAI (celle de ChatGPT).
  Whisper et la voix qui lisait les réponses ne sont plus utilisés. Échap annule à tout moment.
- Un bot Poe hors catalogue ne reçoit pas d'outils et ses appels d'outils ne sont jamais exécutés.
- Sélecteur : pas de « 0k » pour les modèles sans contexte de texte.
- Modèles rangés par catégorie : multifonctions, code, recherche, discussion, images, vidéos, son.
- Bypass : tout ce qui concerne le projet passe sans confirmation, commandes comprises (enfermées dans le projet).
  Bypass total : tout sur le PC, sans confirmation. Dans les deux, les fichiers d'Eclipse restent protégés et sudo refusé.
- Claude Code enfermé en entier dans bubblewrap quand la sandbox est active (sa propre sandbox exige socat).
- Aucune élévation de droits possible pour les commandes et les agents (no_new_privs), même sans bubblewrap ;
  sudo, doas, pkexec, run0 et su refusés où qu'ils soient dans la commande.
- Sans bubblewrap, le bypass ne peut pas s'activer (rien ne pourrait protéger le projet ni les fichiers d'Eclipse).

## 5.0.1 — CLI (26 novembre 2026)
- Poe : les 299 modèles du catalogue, y compris les 99 modèles d'images, de vidéos et de sons (Veo, Kling, Runway,
  Flux, Nano Banana, GPT Image, ElevenLabs, Lyria…), qui étaient écartés. Ils répondent en une fois, comme Poe le
  recommande ; le lien du média est affiché.
- N'importe quel bot public de poe.com s'utilise par son nom : tapez-le dans `/models` (ou `/provider poe`), puis
  « Utiliser le bot Poe ». Un bot hors catalogue ne reçoit pas les outils d'Eclipse, et ses éventuels appels d'outils
  ne sont jamais exécutés.
- Effort réglable aussi pour les modèles qui l'appellent `thinking_level` (Gemini…).
- Une image jointe est acceptée par les modèles qui créent ou retouchent des images.
- Une réponse vide ou tronquée d'un modèle de médias est signalée comme une erreur.

## 5.0.0 — CLI (26 novembre 2026)
Eclipse est réécrit en TypeScript (Bun, OpenTUI, SolidJS), comme OpenCode. Les données de la version Python sont
reprises telles quelles : mémoire, sessions, consommation, clés du trousseau.
### Installation
- Linux x86-64 : un seul exécutable autonome, sans Python ni Node à installer :
  `curl -fsSL https://github.com/ManBoyx/eclipse-releases/releases/latest/download/install.sh | sh`
  (installe `~/.local/bin/Eclipse`, vérifie l'empreinte SHA-256 avant toute installation).
### Nouveautés
- Interface refaite sur le modèle d'OpenCode : accueil, saisie multiligne, historique des messages avec ↑ ↓, liste des
  commandes au clavier, colonne latérale, animations d'attente, défilement et redimensionnement stables.
- `/provider` : aucun fournisseur imposé ; sélecteur avec recherche, modèles récents, API recommandées (dont Poe) et
  agents détectés sur l'ordinateur. Poe : tous les modèles du catalogue reconnus, clé vérifiée sur le compte,
  `/connect` reproposé quand la clé est changée ou supprimée, collage de la clé corrigé.
- `/cg` : Claude Code et Codex travaillent ensemble. Menu (coordinateur, seul, délégation dans un sens ou dans
  l'autre, modèle et effort par agent), un seul agent écrit à la fois, l'autre relit, onglets par agent et par
  sous-agent (points de couleur cliquables). `/cg` a ses propres discussions ; `/new` en sort.
- Permissions : `/perm` propose tous les modes ; le bypass demande le mot de passe de l'ordinateur une fois.
  Sandbox (bubblewrap) active par défaut, `/sandbox` pour la couper ou la remettre.
- Règle absolue : aucun modèle ni agent n'écrit dans les fichiers d'Eclipse. Le travail se fait dans `~/Projets`,
  un dossier par projet, retrouvé quand on reprend le projet. Les outils d'Eclipse refusent ces écritures, et avec
  bubblewrap les commandes et les agents voient les fichiers d'Eclipse en lecture seule, même sandbox coupée et en
  bypass (sans bubblewrap, seuls les outils d'Eclipse refusent). C'est un garde-fou contre les erreurs, pas une
  prison : la sandbox reste la protection forte.
- Un projet ne peut pas modifier le comportement d'Eclipse : l'exécutable ne lit jamais les fichiers `.env` ou
  `bunfig.toml` du dossier ouvert, et un serveur MCP déclaré par le projet (`.eclipse/mcp.json`) n'est lancé
  qu'après `/mcp approuver NOM` (approbation à redonner si sa commande change).
- `/usage` en plein écran (périodes, 30 derniers jours, par modèle, budgets, solde Poe).
- `/voice` : appel vocal avec le modèle ou l'agent choisi (Claude Code compris), transcription whisper.cpp et voix
  piper sur l'ordinateur ; `/voice installer`, `/voice rapide | précis`.
- `!commande` exécute une commande du shell (avec confirmation), commandes d'Eclipse et d'OpenCode réunies sans
  doublon, serveurs MCP partagés avec le desktop.
### Limites connues
- Cet exécutable est pour Linux x86-64. Windows et macOS ne sont pas encore publiés : les clés d'API passent par
  `secret-tool` (trousseau Linux).
- L'application desktop et l'APK Android ne font pas partie de cette version.
- L'installateur contrôle l'empreinte SHA-256 de l'archive ; la signature minisign n'est pas encore en place.

## Non publié
### Applications
- Application desktop (Tauri 2) : onglets de terminal pour le moteur Eclipse et les shells, avec PowerShell 7,
  Windows PowerShell, cmd, WSL et Git Bash sous Windows. Police Nerd Font embarquée, copier-coller et raccourcis adaptés à chaque système.
- Paquets Linux AppImage, .deb, .rpm ; Windows : installateur NSIS, MSI et version portable.
- Mises à jour depuis GitHub, canaux stable et bêta. Avant d'installer : journal des changements affiché,
  empreinte SHA-256 contrôlée et signature vérifiée (liée au numéro de version). Toute vérification qui échoue entraîne un refus.
- Script d'installation Linux (`install.sh`) : vérifie la signature et l'empreinte avant d'installer.
- Application Android (Kotlin) : terminal SSH vers vos machines et Eclipse distant ; secrets chiffrés par l'Android
  Keystore, empreinte des serveurs vérifiée, permission Internet uniquement, mises à jour hors Play Store.
### Sécurité
- Clés d'API uniquement dans le trousseau du système (Secret Service/KWallet, Gestionnaire d'identification Windows) :
  plus aucun repli en clair. Un ancien `credentials.json` est transféré dans le trousseau puis supprimé.
- Audit automatique des dépendances dans la CI (OSV, pip-audit, npm audit) ; bilan dans docs/SECURITE.md.
### Moteur
- Commandes de l'IA sous Windows : PowerShell (commande encodée, accents et guillemets préservés), cmd en UTF-8 ou WSL ;
  le modèle est informé de la syntaxe à utiliser.
- Fins de ligne conservées : un fichier CRLF reste en CRLF, un fichier LF reste en LF (Linux comme Windows).
- Claude Code, OpenCode et Codex installés par npm sous Windows : lancés directement par node (arguments intacts).

## 0.2.0 — 2026-11-13
### Interface (refonte)
- Barre d'état en haut : projet, branche Git, fournisseur et modèle, mode, bypass, jauge de contexte, consommation de la session.
- Saisie **multiligne** (Entrée envoie, Maj+Entrée / Ctrl+J / Alt+Entrée nouvelle ligne), **historique** (↑/↓ en bord), estimation des tokens pendant la frappe.
- Indicateur d'activité animé (réflexion, outil en cours, durée, Échap).
- **Pied de tour** : durée, tokens (mesurés/estimés), points ou USD estimés.
- Carte d'accueil, barre latérale à **onglets** (Session · Conso · Outils), blocs d'outils **repliables d'un clic** (lectures repliées, erreurs toujours dépliées), résumés d'outils lisibles.
- **Diffs toujours affichés** quand une modification est appliquée (même en mode « modifications auto » ou bypass).
- Notifications brèves pour les réglages (au lieu d'encombrer la conversation) ; signal sonore / notification bureau en fin de tour long.

- **Aucun emoji** : icônes **Nerd Fonts** officielles (Material Design, Devicons, Codicons — liste nerdfonts.com 3.5.1), détectées automatiquement ;
  repli sur des symboles texte simples sans police Nerd Font (`/config` → `icons` = auto | nerd | text).
- **Consommation réorganisée** en cadres titrés et séparés : Fournisseur → Abonnement (une partie par fenêtre 5 h / 7 j : utilisé, écoulé, rythme,
  renouvellement) → Cette session → Budget → Totaux locaux, libellés alignés, nature de chaque valeur indiquée.
- **Abonnements** (Claude Code, Codex, Kiro, OpenCode…) : c'est l'abonnement qui gère la consommation — `/define-token`, `/rate` et `/spent` ne sont plus
  proposés et aucun budget en points n'est affiché ; seule une limite `/limit` propre à Eclipse reste possible (et s'affiche si elle existe).

### Fonctions
- **Modèles gratuits** (`/free`, `eclipse free`) : OpenCode sans compte (mode délégué), OpenRouter `:free`, Ollama local (démarrage et téléchargement guidés), offres gratuites par clé ; `/models free`.
- **Images jointes** (`@image.png`, `/attach`) : modèles multimodaux par API, Claude Code (entrée stream-json), OpenCode (`--file`).
- Outil **`web_fetch`** (lecture de pages web, confirmation, alerte sur les adresses locales/privées).
- **Paramètres d'échantillonnage** standard (temperature, top_p, seed, top_k, pénalités) selon le catalogue de chaque modèle (`/options`).
- `/retry` (`/regenerate`), `/edit`, `/fork`, suppression de session (Ctrl+D dans `/sessions`), `/add-dir`, `/system` (consignes personnelles globales et du projet), `/config` (tous les réglages), `/doctor`, `/context`, `/diff`, `/attach`, `/login`, `/logout`.
- Commandes-prompts intégrées : `/review`, `/explain`, `/tests`, `/fix`, `/commit`, `/plan` (remplaçables par vos commandes personnalisées).
- Préréglages Cerebras et GitHub Models ; modalités d'entrée et gratuité lues dans les catalogues (Poe, OpenRouter, OpenCode Zen).
- Sous-commandes `eclipse free`, `eclipse doctor`.

### Corrections
- Ouvrir ou reprendre une session dont le dossier n'existe plus affiche un message clair au lieu de planter.

## 0.1.0 — 2026-11-09 → 11-10
Première version : agent à outils natifs, Neural Memory Engine, budgets locaux, MCP, mode Claude Code, commandes OpenCode, skills/plugins/modes, fournisseurs par clé, agents délégués, barres de progression, `/usage`, `/effort`, bypass, mode fusion.
