# JereLink 1.5

Application Windows x64 pour afficher et piloter un iPhone branché en USB. Version en cours d’essai.

[Télécharger JereLink 1.5](https://github.com/jeremylevrai/JereLink/releases/tag/v1.5.0)

## Nouveautés

- Interface inspirée d’iOS et grandes commandes regroupées.
- Modes clair et sombre, avec choix conservé au redémarrage.
- Nouveau suivi du glissement, geste du bord inférieur et molette progressive dans le lecteur vidéo avec décodage JereLink (MJPEG).
- Boutons de collage UTF-8 : accents, emojis et retours à la ligne.

## Installation

Télécharger `JereLink-1.5-iOS-Windows-x64.zip` dans les fichiers de la version, puis l’extraire entièrement. Ouvrir `Lancer-JereLink.cmd` pour lancer l’application. `Installer-JereLink.cmd` ajoute les raccourcis et l’entrée JereLink 1.5.0 aux applications installées de Windows.

Le ZIP portable contient également les sources de l’application (`src/`, `backend/`), les tests, les scripts de compilation et les notices des dépendances. Les archives « Source code » générées automatiquement par GitHub reflètent le dépôt et ne remplacent pas ce paquet complet.

## Connexion et limites

Le contrôle demande les pilotes Apple, l’appairage et les services développeur iOS. L’espace Diagnostic aide à configurer la connexion.

Les nouveaux gestes concernent le lecteur MJPEG. Le lecteur HEVC natif et le mode par captures conservent leurs commandes précédentes. Des gestes ont été vérifiés sur un iPhone par envois temporisés ; la fluidité à la souris et l’insertion du collage dans les applications iOS restent à confirmer. La compatibilité iPad reste à vérifier.

Le collage remplace le presse-papiers de l’iPhone au clic et conserve celui de Windows. Il n’effectue aucune synchronisation automatique et n’ajoute pas de touche Entrée.
