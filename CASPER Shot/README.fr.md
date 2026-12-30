# CASPER Shot

[English](README.md) · **Français** · [日本語](README.jp.md) · [中文](README.zh-CN.md)

Un tout petit outil de capture d'écran pour Windows, dans la zone de notification.

- `PrintScreen` (Impr. écran) capture l'écran sous le curseur.
- `Shift+PrintScreen`, ou un clic sur l'icône, capture une zone : glisser pour la choisir, ou cliquer sur une fenêtre. Échap annule.
- **Pick a Color**, dans le menu de l'icône, copie la couleur d'un pixel (`#dd2e44`) : une loupe suit le curseur, les flèches avancent d'un pixel.

Chaque capture est copiée dans le presse-papiers et enregistrée en WebP, dans un dossier par mois. Un aperçu s'affiche brièvement : un clic ouvre l'image, un clic droit son dossier. Le menu de l'icône permet aussi de couper les raccourcis et de lancer CASPER Shot avec Windows.

## Réglages

Menu de l'icône → **Settings** ouvre `state.json` ; **Reload** applique les changements.

| Clé | Contenu |
|---|---|
| `quality` | Qualité WebP, de 0 à 99 ; 100 est sans perte |
| `hotkey_fullscreen`, `hotkey_region` | `Ctrl`, `Alt`, `Shift`, `Win` avec une lettre, un chiffre, F1 à F12 ou `PrintScreen` |
| `save_path` | Dossier des captures |
| `preview_percent` | Taille de l'aperçu, en % de l'écran ; 0 pour aucun |
| `preview_duration_ms` | Durée de l'aperçu |

Si l'infobulle de l'icône indique « hotkeys unavailable », un raccourci est mal écrit dans `state.json`.

## Licence

Gratuit pour un usage personnel et non commercial : voir [LICENSE](../LICENSE) (en anglais). À télécharger uniquement depuis les [releases](https://github.com/Nyaldee/nyaruhodo/releases). [Claude](https://claude.com), l'IA d'Anthropic, a contribué au code.
