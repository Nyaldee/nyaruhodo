# SYNCHRO Mapper

[English](README.md) · **Français** · [日本語](README.jp.md) · [中文](README.zh-CN.md)

Un testeur de manettes, de clavier et de souris pour Windows et Linux, qui mesure aussi leur fréquence de rapport et change une manette en clavier et souris.

- **Manettes** : sticks bruts (un drift se voit tel quel), gâchettes, boutons, batterie et vibrations. Les boutons sont nommés d'après leur position, comme sur une manette Xbox. Les manettes d'une autre disposition montrent des boutons numérotés et des jauges, sans vibrations sous Windows.
- **Clavier et souris** : ce qui est maintenu, et la dernière touche, le dernier clic ou cran de molette, tant que la fenêtre a le focus.
- **Fréquence de rapport** : fréquence, intervalle moyen, gigue et plus long intervalle sur les 2 dernières secondes, tant que la fenêtre a le focus. Garder un stick ou la souris en mouvement pour la mesurer. Ce n'est pas la latence, qu'aucun logiciel ne peut mesurer seul.
- **Mapping** : l'activer, puis cliquer sur un bouton ou un stick pour lui donner une touche, un clic, la molette ou la souris. Un profil lié à des programmes ne sert que dans ceux-ci. Fermer la fenêtre laisse le mapping actif dans la zone de notification. Un jeu qui lit déjà la manette reçoit les deux, un jeu lancé en administrateur sous Windows ne répond que si SYNCHRO Mapper l'est aussi, et certains anti-triche interdisent les touches simulées.

Sous Windows, `P1` à `P4` donnent l'ordre des joueurs, qui suit l'ordre de branchement : pour qu'une manette soit le joueur 1, tout débrancher et la brancher en premier.

Sous Linux, les souris et certaines manettes ne se mesurent qu'avec un accès en lecture à `/dev/input` et `/dev/hidraw*` (souvent le groupe `input`, ou root). Le mapping demande un accès en écriture à `/dev/uinput`, que les règles udev de Steam donnent souvent déjà. Sous Wayland, les profils liés à des programmes ne reconnaissent que ceux qui passent par XWayland, comme la plupart des jeux.

## Licence

Gratuit pour un usage personnel et non commercial : voir [LICENSE](../LICENSE) (en anglais). À télécharger uniquement depuis les [releases](https://github.com/Nyaldee/nyaruhodo/releases). [Claude](https://claude.com), l'IA d'Anthropic, a contribué au code.
