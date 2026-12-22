# STARSHIP — Version Mobile (iPhone)

Version **responsive mobile** de STARSHIP/STARTRECK, optimisée pour iPhone
et navigateurs mobiles. L'interface s'adapte automatiquement à l'écran.

## Ce qui a été adapté pour mobile

- **Design responsive** : la grille passe en colonne unique sur petit écran
- **Boutons tactiles** : taille minimale 44×44px (normes Apple)
- **Safe areas** : support de l'encoche et du home indicator iPhone
- **Fonts 16px** : évite le zoom automatique iOS sur les champs de texte
- **Player vidéo** : format portrait 9:16 optimisé pour l'écran iPhone
- **Header sticky** : reste visible en scrollant
- **PWA ready** : meta tags Apple pour ajout à l'écran d'accueil

## Installation sur PC (pour héberger l'app)

L'app est un serveur Python (FastAPI). Pour l'utiliser sur iPhone, il faut
qu'elle tourne sur un serveur accessible depuis votre téléphone.

### Option 1 : Serveur local + tunnel (pour tester)

```bash
# Installer les dépendances
pip install -r requirements.txt

# Lancer le serveur
uvicorn server.main:app --host 0.0.0.0 --port 7891
```

Puis exposez le port 7891 avec un tunnel (ngrok, Cloudflare Tunnel, etc.)
et ouvrez l'URL dans Safari sur votre iPhone.

### Option 2 : Hébergement cloud

Déployez sur un service comme Railway, Render, ou un VPS, puis accédez-y
depuis Safari sur iPhone.

## Utilisation sur iPhone

1. Ouvrez l'URL du serveur dans **Safari**
2. Collez vos clés API dans le champ « Clés API »
3. Appuyez sur **ARMER LA FLOTTE**
4. Écrivez votre demande dans « Ordre de mission »
5. Appuyez sur **LANCER LA FLOTTE**
6. Pour ajouter à l'écran d'accueil : Safari → Partager → "Sur l'écran d'accueil"

## Structure du projet

```
Starships-/
  requirements.txt       Dépendances Python
  cles.exemple.json      Modèle de configuration des clés
  server/
    __init__.py
    main.py              Serveur FastAPI + API
    maitre.py            Orchestrateur multi-agents
    fleet.py             Gestion de la flotte de clés API
    leecher.py           Recherche multi-moteurs
    scenes.py            Décors SVG animés
    rendu.py             Export MP4 (ffmpeg)
    agents.py            Prompts du comité
  web/
    index.html           Page principale (mobile-ready)
    hud.css              Styles responsive (iPhone optimisé)
    hud.js               Logique JavaScript
    vendor/
      chart.umd.min.js   Chart.js (vendored)
```

## API

| Route | Rôle |
|---|---|
| `POST /api/mission` | Lance une mission |
| `GET /api/events` | Flux SSE temps réel |
| `GET /api/flotte` | État des clés API |
| `POST /api/cles` | Armer la flotte à chaud |
| `GET /api/historique` | Archive des missions |
| `POST /api/mission/{id}/export` | Export MP4 du film |

## Notes

- Les clés API sont stockées localement sur le serveur (`~/STARTRECK/cles.json`)
- L'export MP4 nécessite ffmpeg installé sur le serveur
- Les voix utilisent la synthèse vocale du navigateur (Web Speech API)
