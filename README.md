# JereLink 1.1

Logiciel Windows (C# / .NET 10 / WinUI 3) pour voir et piloter un iPhone branché en USB. Thème sombre néon violet, gros boutons faciles à cliquer au joystick.

## Installer

1. Double-cliquer sur **`Construire.cmd`** (compile et lance les tests) si `artifacts/app/JereLink.exe` n’existe pas ou si le code a changé.
2. Double-cliquer sur **`Installer-JereLink.cmd`** : copie JereLink dans `%LOCALAPPDATA%\Programs\JereLink`, crée les raccourcis Bureau et Menu Démarrer, et l’ajoute dans « Applications installées » de Windows (désinstallation possible depuis là).

Sans installer : `Lancer-JereLink.cmd`.

## Vidéo en direct (comme Vysor)

Par défaut, JereLink affiche l’écran de l’iPhone en vidéo fluide dans une fenêtre compacte. On clique et on glisse directement sur l’écran, sans interrupteur à activer. Après un clic sur l’écran, le clavier du PC tape directement dans l’iPhone ; un clic droit sur l’écran correspond au bouton Accueil.

L’iPhone envoie de la vidéo HEVC. Si Windows ne sait pas la décoder (pas d’extension HEVC), JereLink la décode lui-même avec FFmpeg (`backend/live_relay.py`) et l’affiche en images JPEG. Le choix est automatique. Le mode « captures » (ancienne méthode) reste disponible en désactivant « Vidéo en direct ».

Bouton en haut à droite du panneau « Commandes » : quitter ou réactiver le mode compact.

## Pages

- **iPhone** : aperçu de l’écran (vitesse réglable de 0,3 à 5 s), contrôle à la souris (clic, glisser, molette), saisie de texte, plein écran (Échap pour sortir), premier plan, capture enregistrée sur le PC, vidéo expérimentale. Panneau de commandes : Accueil, Multitâche, Centre de contrôle, Notifications, Retour, Recherche, Verrouiller, Siri, Silence, Volume +/−, Défiler, Page ←/→, Entrée, Effacer.
- **Infos** : nom, modèle, version d’iOS, batterie, stockage.
- **Raccourcis** : une touche du PC par commande (F1 Accueil, F2 Multitâche, F3 Centre de contrôle, F4 Notifications, F5 Capture, F6 Siri, F7 Silence, F8 Verrouiller, F9 Retour, F10 Recherche, F11 Plein écran, F12 Premier plan, Page préc./suiv. Volume, flèches pour défiler). Modifiables. Option « raccourcis globaux » : Ctrl + Alt + touche depuis n’importe quelle application.
- **Diagnostic** : Appairer, Diagnostic complet, Monter l’image développeur, rapports et journal.
- **Réglages** : lancer avec Windows, démarrer caché, icône près de l’horloge, la croix cache au lieu de quitter, aperçu/contrôle automatiques, premier plan, dossier des captures (par défaut `Images\JereLink`).

Les réglages sont enregistrés dans `%LOCALAPPDATA%\JereLink\settings.json`. Une seule instance de JereLink tourne à la fois.

## Fonctionnement

Brancher l’iPhone, le déverrouiller, accepter « Faire confiance ». JereLink lit les infos puis lance le diagnostic automatiquement. Le contrôle (tactile, boutons, texte) demande un diagnostic réussi et l’interrupteur « Contrôle de l’iPhone ». Si les services développeur manquent : activer le mode développeur sur l’iPhone puis « Monter l’image développeur ».

Texte : ASCII uniquement (pas d’accents), clavier de l’iPhone réglé en anglais US.

## Technique

- `src/` : interface WinUI 3 (MainWindow, Settings, Shortcuts, NativeHost pour la barre système et les raccourcis globaux, Bridge pour le backend).
- `backend/bridge.py` : Python + pymobiledevice3, JSON par ligne. Commandes : devices, info, diagnose, pair, mount, screenshot, gesture, type, key, button, shortcut, video, video_stop.
- `backend/live_relay.py` : relais vidéo HEVC → MJPEG avec page tactile/clavier.
- `tests/test_backend.py` : 32 tests ; `tests/test_relay.py` : 4 tests du relais (vraie vidéo HEVC). `Construire.cmd` compile puis lance les tests.
- `_sauvegarde-v0.1/` : copie du code de la version 0.1.
- `docs/` : architecture, résultats et licences de la v0.1.
