# MAGI Launcher

<p align="center">
  <img src="MAGI Launcher.png" alt="MAGI Launcher">
</p>

[English](README.md) · **Français** · [日本語](README.jp.md) · [中文](README.zh-CN.md)

Un lanceur d'applications entièrement au clavier pour Windows et Linux : `Ctrl+Espace`, quelques lettres, Entrée.

## Ce qu'il fait

Taper pour chercher parmi ses applications, ou bien :

- un **calcul** (`2*(3+4)`) ou une **couleur** (`#3a8ea0`) : Entrée le copie ;
- **autre chose** : c'est lancé comme avec Win+R.

La liste contient aussi les outils de MAGI :

| Outil | |
|---|---|
| **Fenêtres** (`Tab`) | Passer à une fenêtre ouverte, la fermer (`Suppr`) ou la tuer (`Maj+Suppr`) |
| **Timer** | `5m`, `90s`, `1h` |
| **Note** | Notes rapides, copiées avec Entrée |
| **Copy History** | Les textes copiés, gardés en mémoire seulement, jamais sur le disque |
| **Auto-restart** | Relance les programmes listés dès qu'ils se ferment |
| **Auto-kill** | Ferme les programmes listés dès qu'ils tournent. Désactivé par défaut ; il agit 10 secondes après son activation |
| **Recycle Bin** | La parcourir, ou la vider (`Maj+Entrée`) |
| **Eject** | Éjecter un disque USB |
| **Emoji**, **Theme**, **Font**, touches multimédias | |

`Maj+Suppr` est l'option forte : tuer une fenêtre de l'Explorateur ferme aussi un instant la barre des tâches, et forcer une éjection peut abîmer un fichier en cours d'écriture.

## Touches

| Touche | Action |
|---|---|
| `↑` `↓`, `←` `→` | Avancer d'une ligne, de dix |
| `Entrée` / `Maj+Entrée` | Lancer / montrer dans son dossier |
| `Suppr` / `Maj+Suppr` | Dans un outil : retirer l'entrée / toutes |
| `Échap` | Revenir, puis fermer |
| `Ctrl+1` … `Ctrl+0` | Taille de la fenêtre, de 10 % à 100 % de la largeur de l'écran |
| `Ctrl+-` / `Ctrl+=` | Bordure |

Le menu de l'icône de notification active ou coupe chaque fonction, lance MAGI à l'ouverture de session (**Launch at Startup**) et permet de quitter.

**Resize Menu** (Windows, désactivé par défaut) : un clic droit au bord d'une fenêtre, là où le curseur devient les flèches de redimensionnement, lui donne l'une des tailles choisies, la centre ou la place dans un coin ou contre un bord (**Position**). **Edit sizes...** ouvre leur liste, `["1280x720", "1920x1080"]`.

## Ses applications

Déposer des raccourcis ou des scripts dans un dossier `shortcuts` à côté de l'exécutable, ou les lister dans `apps.local.json` (les mises à jour n'y touchent jamais ; `apps.local.example.json` est un exemple tout prêt), puis choisir **Reload** :

```json
{
  "apps": [
    { "name": "Bloc-notes", "path": "%windir%\\system32\\notepad.exe" },
    { "name": "Mon script", "path": "A:/Scripts/truc.ps1", "cwd": "A:/Scripts", "hidden": true }
  ]
}
```

`path` accepte un programme avec ses arguments, un fichier, un dossier ou une adresse. `cwd` (dossier de départ) et `hidden` (sans fenêtre) sont facultatifs. Une entrée du même nom qu'une entrée fournie la remplace.

Le raccourci, le texte du champ de recherche et l'horloge se règlent dans `state.json` (`hotkey`, `placeholder_text`, `show_clock`).

## Linux

- Sous Wayland, associer l'exécutable à un raccourci dans les réglages du bureau : le relancer affiche ou masque MAGI. La liste des fenêtres reste vide.
- Certains outils utilisent `xdg-open`, `udisksctl` (Eject), `playerctl` et `pactl` (touches multimédias).
- Le Resize Menu n'est pas disponible.

## Licence

Gratuit pour un usage personnel et non commercial : voir [LICENSE](../LICENSE) (en anglais). À télécharger uniquement depuis les [releases](https://github.com/Nyaldee/nyaruhodo/releases). [Claude](https://claude.com), l'IA d'Anthropic, a contribué au code.
