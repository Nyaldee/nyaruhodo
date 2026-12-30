# LCL Converter

[English](README.md) · **Français** · [日本語](README.jp.md) · [中文](README.zh-CN.md)

Un convertisseur en lot pour Windows et Linux, basé sur ffmpeg.

1. **Ajouter** des fichiers, des dossiers ou des liens (YouTube, Bandcamp, SoundCloud et tout ce que lit yt-dlp).
2. **Choisir un preset** : YouTube, Instagram, taille de fichier visée, copie sans réencodage, MP3, Opus, FLAC, WAV, WebP, GIF, emojis et stickers Discord.
3. **Convertir**. Les résultats vont à côté de chaque fichier, ou dans le dossier choisi, sans jamais rien écraser. La commande ffmpeg s'affiche en direct et peut être copiée.

Les lignes sous la liste ajustent le preset : définition, cadence, format vertical, HDR, encodeur, qualité, logo (fixe ou animé), canaux, son étouffé, vieille radio, volume, fondus, musique, pochette et nom du fichier sur l'image.

Sous Windows, ffmpeg et yt-dlp sont téléchargés à la première utilisation, après confirmation ; ffprobe, facultatif, s'installe depuis les réglages. Sous Linux, installer ffmpeg avec le gestionnaire de paquets. Le bouton rond de la barre de titre ouvre les réglages : thème, versions des outils, remise à zéro des presets.

**Edit Tracks** réunit les pistes d'un ou plusieurs fichiers dans un nouveau MKV ou MP4, sans réencoder, ou extrait un seul son ou sous-titre dans son propre format (SRT, FLAC, M4A...) : les choisir, les ranger (en les glissant, ou avec `Alt`+flèches), régler leur langue, leur titre, les drapeaux par défaut et forcé, et leur décalage. L'original est gardé, sauf si on choisit de le remplacer une fois le nouveau fichier vérifié.

## Ses propres presets

Les mettre dans un fichier JSON à côté de l'exécutable, avec `presets` dans son nom (`presets.local.json`) : les mises à jour n'y touchent jamais. `presets.json` contient ceux fournis, de bons exemples de départ.

```json
{ "presets": [{ "name": "MP4 H.264", "kind": "video", "extension": "mp4", "video": ["-c:v", "libx264"], "audio": ["-c:a", "aac"], "crf": { "default": 20, "max": 51 } }] }
```

| Clé | Contenu |
|---|---|
| `name`, `kind`, `extension` | Nom, `video`, `audio` ou `image`, extension de sortie (absente pour une copie) |
| `video`, `audio`, `subtitles` | Arguments ffmpeg de chaque flux |
| `filter`, `logo_filter`, `finish` | Filtres avant le logo, sur le logo, et en dernier |
| `crf` | Qualité réglable : `default` et `max` |
| `encoders` | Encodeurs de carte graphique : `name`, `video`, `quality` |
| `channels` | Choix du son : `name`, `args` |
| `hdr` | Variante pour les sources HDR |
| `cover` | `true` : prend une pochette |
| `target_size` | `true` : vise la taille choisie, en deux passes |
| `max_kb`, `attempts` | Taille maximale d'une image, et les réglages essayés dans l'ordre |

## Licence

Gratuit pour un usage personnel et non commercial : voir [LICENSE](../LICENSE) (en anglais). À télécharger uniquement depuis les [releases](https://github.com/Nyaldee/nyaruhodo/releases). [Claude](https://claude.com), l'IA d'Anthropic, a contribué au code.
