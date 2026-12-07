# MeteoHub S3

*Lire dans une autre langue : [English](README.md) · **Français** (ce document).*

[![Version](https://img.shields.io/badge/version-1.64.2-blue)](CHANGELOG.md)

> **Version minimale valide : 1.9.0**

## Documentation complète
- [Index de la documentation](docs/index.md)

## Documentation Débutant
- [Guide Débutant](docs/beginner/index.md)

## Présentation
MeteoHub S3 est un projet PlatformIO pour ESP32-S3 centré sur un tableau de bord OLED (SH1106/SSD1306 via U8g2). Il affiche les mesures intérieures, les métriques extérieures reçues par ESP-NOW depuis la sonde déportée, les prévisions météo, les logs et l'état système.

## Matériel nécessaire
Deux montages sont supportés, un environnement PlatformIO chacun :

| | `hub-oled` (historique) | `hub-supermini` (simplifié) |
|---|---|---|
| Carte | ESP32-S3 DevKitC-1 N16R8 (16 Mo / 8 Mo PSRAM) | ESP32-S3 Super Mini (4 Mo / 2 Mo PSRAM), comme la sonde |
| Écran | OLED 1,3" SH1106 (I2C) | OLED 0,96" JMD0.96D-1, SSD1306 (I2C) |
| Commandes | encodeur HW-040 + boutons Back et Confirm | un seul bouton (court = suivant, long = menu / valider) |
| Capteurs | AHT20 + BMP280 | AHT20 + BMP280 |
| Carte SD | module SPI avec détection de carte | module SPI (détection optionnelle) |

Carte SD optionnelle pour l'archivage long terme (recommandé : FAT32, 4-32 Go).
Câblage : [docs/hardware_wiring.md](docs/hardware_wiring.md).

## Compilation
- Installer PlatformIO dans VS Code
- Sélectionner l'environnement de sa carte : `hub-oled` ou `hub-supermini` (par défaut ; premier flash de la Super Mini en USB : sa table de partitions 4 Mo ne passe pas par OTA). `hub-oled-test` compile le même code avec la configuration du banc de test (voir docs/configuration.md)
- Build : `platformio run`
- Upload : `platformio run --target upload`

## Fonctionnalités principales (Nouveautés v1.9.x)
- **Stockage binaire compact de l'historique** : arborescence symétrique intérieur/extérieur, fichiers binaires par jour sous `/history/indoor/AAAA/MM/…` et `/history/outdoor/AAAA/MM/…`, avec en-tête de fichier (compatibilité ascendante) et fichiers `.stats` journaliers. Accès direct aux mesures, bien plus compact que le CSV. Le CSV ne sert qu'à l'export. Un effacement complet est disponible depuis la page Système (`POST /api/history/clear`).
- **Affichage de l'historique accéléré (v1.8.0)** : lecture séquentielle par blocs (sans seek par mesure) et cascade de fréquence SPI de la carte SD (20/10/4/1 MHz, validée par un test écriture + relecture) accélèrent nettement le chargement, avec repli fiable.
- **Page Historique (visualisation seule)** : source (Extérieur / Intérieur / **les deux** sur un même axe de temps) et période (24 h / 48 h / 7 j / 30 j / aujourd'hui / plage personnalisée) ; l'axe de temps s'adapte à la période choisie. Ligne de synthèse optionnelle par grandeur, curseur d'échelle « Zoom » inversé et bascule « Temps réel ». L'analyse approfondie vit dans morfAnalytics.
- **Page Système (hub)** : mise à jour OTA, luminosité de la NeoLED et calibration des capteurs intérieur et extérieur (température, humidité, pression) et altitude de chacun (persistées en NVS), exports CSV/configuration, accès au gestionnaire de fichiers et aux logs. Menu principal réduit à quatre entrées : Tableau de bord, Statistiques, Historique, Système.
- **Qualité des données et robustesse capteur (v1.6.x)** : lectures I2C validées, réessayées, avec récupération automatique du bus après échecs ; les lectures ratées ne sont pas enregistrées. Les valeurs aberrantes sont écartées des graphes (cohérence temporelle) et des statistiques (médiane/MAD robuste), les données brutes restant conservées.
- **Monitoring des logs par UDP (v1.9.0)** : les logs applicatifs et ceux du cœur ESP (WiFi, I2C, watchdog…) sont diffusés en UDP pour un suivi à distance sans fil (ex. dans Tabby), sans câble série. Configurable dans `config.h`.
- **Écritures SD fiables** : `flush()` explicite et protection par Mutex contre la corruption de fichiers.

## Utilisation
Voir [Guide utilisateur](docs/user_guide.md) pour le détail de la page Historique, de la page Système, des échelles et des exports.

### Note sur la carte SD
Pour éviter toute corruption, assurez-vous que :
1. La carte est formatée en **FAT32** (taille d'allocation 32 ko).
2. Le système est correctement éteint avant de retirer la carte (bien que le `flush()` protège les données à chaque écriture).
3. Sauvegardez le dossier `/history` avant une mise à jour majeure du firmware (le format binaire est migré automatiquement, mais une sauvegarde reste prudente).

---

`config.h` est compilé dans le firmware ; les ressources web de `data/` sont minifiées puis embarquées au build (`scripts/embed_web_files.py`). La configuration effective peut être exportée depuis la page **Système** ou via `GET /api/config/export`. Les réglages d'exécution (ex. luminosité de la NeoLED) sont conservés en NVS.

## Intégration continue

Des workflows GitHub Actions vivent dans `.github/workflows/` (générés par le script morfTools
`gen-ci-workflows.py`) :

- **`ci.yml`** : à chaque push sur une branche (donc au merge vers `main`), sur un tag `v*` dont
  le commit n'a pas encore de run réussi, et sur les pull requests de forks, compile et lance les tests sous
  PlatformIO (le firmware, plus les tests natifs s'il y en a). Les changements de documentation seule l'ignorent et un run périmé est annulé
  par un commit plus récent.
