# Silent CMD

[English](README.md) · **Français** · [日本語](README.jp.md) · [中文](README.zh-CN.md)

Lance une commande ou un script sous Windows sans fenêtre de console, depuis un raccourci ou le Planificateur de tâches.

```
silent_cmd.exe [options] <commande> [arguments...]
```

| Option | Effet |
|---|---|
| `--delay <secondes>` | Attend avant de lancer la commande |
| `--dir <chemin>` | La lance dans ce dossier |
| `--log <fichier>` | Écrit sa sortie dans ce fichier, remplacé à chaque fois |
| `--nowait` | N'attend pas qu'elle se termine |

```
silent_cmd.exe --delay 5 --dir "C:\Work" --log out.log monscript.bat arg1 arg2
```

Le code de sortie est celui de la commande ; `1` si elle ne peut pas être lancée, `2` si une option est incomplète.

Un `.bat` ouvert par double-clic fait toujours clignoter une console : créer plutôt un raccourci vers `silent_cmd.exe`, avec le script en argument.

## Licence

Gratuit pour un usage personnel et non commercial : voir [LICENSE](../LICENSE) (en anglais). À télécharger uniquement depuis les [releases](https://github.com/Nyaldee/nyaruhodo/releases). [Claude](https://claude.com), l'IA d'Anthropic, a contribué au code.
