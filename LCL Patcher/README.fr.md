# LCL Patcher

[English](README.md) · **Français** · [日本語](README.jp.md) · [中文](README.zh-CN.md)

Un patcheur dans les deux sens pour Windows et Linux. Un patch `.lps` change l'original en version modifiée, et inversement. Les fichiers peuvent avoir n'importe quelle taille.

- **Apply Patch** : choisir un patch, puis le fichier. S'il est déjà patché, l'application propose de restaurer l'original.
- **Create Patch** : choisir l'original et la version modifiée, puis enregistrer le patch.
- **Scramble File** : enregistre une copie illisible d'un fichier, et le patch qui la répare.
- **Verify Patch** : affiche la taille et le SHA-256 des fichiers attendus par un patch.
- **Cut File** : coupe un fichier en morceaux de la taille voulue (`film.iso.001`, `.002`…). Ce sont des tranches brutes : 7-Zip sait aussi les recoller.
- **Join Pieces** : choisir un morceau, l'application retrouve les autres et prévient s'il semble en manquer un.
- **Resize File** : choisir un fichier, puis taper une taille : lui donner exactement cette taille, la couper au début ou à la fin, ou ajouter autant de zéros. Peut aussi retirer le remplissage de 00 ou de FF à la fin. Le résultat est un nouveau fichier.

Les fichiers peuvent aussi se déposer sur les boutons : le patch et son fichier ensemble sur **Apply Patch**, l'original sur **Create Patch**.

Chaque résultat est vérifié avant de remplacer le fichier : en cas d'échec, celui-ci reste intact. Un patch protège des erreurs, pas de la malveillance : n'appliquer que ceux d'une source de confiance.

**Réglages** (bouton rond de la barre de titre) : ouvrir les `.lps` par double-clic, écrire un `.log` à côté de chaque résultat, thème de couleurs.

## Ligne de commande

```
lcl_patcher apply <patch.lps> <fichier> [--force] [--log]
lcl_patcher restore <patch.lps> <fichier> [--log]
lcl_patcher create <original> <modifié> <patch.lps> [--log]
lcl_patcher scramble <fichier> <brouillé> <patch.lps> [--log]
lcl_patcher verify <patch.lps>
lcl_patcher cut <fichier> <taille, par exemple 700MB>
lcl_patcher join <morceau> <fichier recollé> [--force]
lcl_patcher resize <fichier> [<taille> | +<taille> | -<taille> | trim] [--cut-start <taille>] [--output <fichier>]
```

Sans `--output`, `resize` modifie le fichier sur place, et le crée s'il n'existe pas. `+` ajoute des zéros, `-` coupe la fin, `trim` retire le remplissage. Sans taille, il affiche l'actuelle.

`--force` patche un fichier que le patch ne reconnaît pas, ou recolle des morceaux qui semblent incomplets. Code de sortie : `0` succès, `1` échec, `2` commande mal formée. Dans un `cmd` interactif sous Windows, utiliser `start /wait /b lcl_patcher …`.

## Licence

Gratuit pour un usage personnel et non commercial : voir [LICENSE](../LICENSE) (en anglais). À télécharger uniquement depuis les [releases](https://github.com/Nyaldee/nyaruhodo/releases). [Claude](https://claude.com), l'IA d'Anthropic, a contribué au code.
