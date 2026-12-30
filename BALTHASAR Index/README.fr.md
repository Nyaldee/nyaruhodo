# BALTHASAR Index

[English](README.md) · **Français** · [日本語](README.jp.md) · [中文](README.zh-CN.md)

Trouve les fichiers et les dossiers par leur nom sous Windows, à mesure de la frappe, parmi des millions de fichiers.

Au premier lancement, choisir comment lire les disques :

- **With a service** : directement dans la MFT, la table où chaque disque NTFS liste tous ses fichiers. Windows demande l'autorisation une seule fois. Le service ne tourne que le temps de lire.
- **As administrator** : pareil, sans rien installer, mais Windows demande à chaque lancement.
- **Folder by folder** : sans autorisation, mais plus lent, et certains dossiers système restent fermés.

La lecture des disques n'y écrit jamais rien. L'index est gardé dans `index.db`, à côté de l'exécutable. Tant que l'appli est ouverte, il suit les changements en direct. Les deux premières façons rattrapent aussi ceux faits quand elle était fermée ; sinon, appuyer sur `F5`. Avant de supprimer l'appli, choisir une autre façon que le service : cela le retire.

Les disques NTFS, clés USB comprises, s'ajoutent quand on les branche ; en administrateur, appuyer sur `F5`. Les autres (FAT32, exFAT) s'activent dans les réglages : ils sont toujours lus dossier par dossier.

## Recherche

| Taper | Pour trouver |
|---|---|
| `vacances 2024` | Les noms avec les deux mots, sans tenir compte des accents ni des majuscules |
| `projets\rapport` | Ce texte dans le chemin complet ; `projets\` seul donne tout ce que contiennent ces dossiers |
| `ext:mkv;mp4` | Les fichiers de ces extensions |
| `>1gb`, `<500kb` | Les fichiers au-dessus ou au-dessous d'une taille |
| `!mot` | Les noms sans ce mot |
| `"deux mots"`, `mkv \| mp4` | Ce texte exact ; l'un ou l'autre |
| `*.mkv` | Le nom entier : `*` remplace ce qu'on veut, `?` un caractère |
| `video:`, `audio:`, `image:`, `doc:`, `zip:`, `exe:` | Les fichiers de cette sorte |
| `file:`, `folder:`, `empty:` | Seulement les fichiers, seulement les dossiers, les dossiers dont rien n'est dans l'index : aussi ceux laissés de côté ou fermés à l'appli |
| `dm:today`, `dm:lastweek`, `dm:2026-12`, `dm:>2025` | Ce qui a été modifié à ce moment : `today`, `yesterday`, `this` ou `last` suivi de `week`, `month` ou `year`, ou une date |

## Touches

| Touche | Action |
|---|---|
| `Entrée`, `Ctrl+Entrée` | Ouvrir, montrer dans le dossier |
| `Ctrl`+clic, `Maj`+clic, `Ctrl+A`, glisser hors d'un nom | Choisir plusieurs résultats |
| `Ctrl+C`, `Ctrl+X`, `Ctrl+V` | Copier, couper et coller des fichiers, y compris avec l'Explorateur |
| Glisser un nom | Emmener les fichiers dans un dossier de la liste, ou vers toute appli qui les accepte |
| `Ctrl+Maj+C` | Copier le chemin |
| `F2` | Renommer |
| `Suppr`, `Maj+Suppr` | Mettre à la corbeille, supprimer définitivement |
| `F5`, `Ctrl+R` | Relire les disques |
| `Ctrl+,` | Réglages |

`Suppr` et `Ctrl+A`, `C`, `X`, `V` agissent sur les fichiers après un clic dans la liste ou une flèche ; pendant la frappe, ils agissent sur le texte. Un clic droit sur un résultat propose les mêmes actions, un clic sur un titre de colonne trie.

**Réglages** (bouton rond de la barre de titre) : disques et dossiers à laisser de côté, façon de les lire, lancement au démarrage, thème.

Fermer la fenêtre, ou `Échap` sur une recherche vide, garde l'appli dans la **zone de notification**, prête à chercher. Un clic sur son icône la ramène ; un clic droit montre ce qui a été modifié aujourd'hui, met à jour l'index, ouvre les réglages ou quitte. Lancée au démarrage, elle y reste.

## Licence

Gratuit pour un usage personnel et non commercial : voir [LICENSE](../LICENSE) (en anglais). À télécharger uniquement depuis les [releases](https://github.com/Nyaldee/nyaruhodo/releases). [Claude](https://claude.com), l'IA d'Anthropic, a contribué au code.
