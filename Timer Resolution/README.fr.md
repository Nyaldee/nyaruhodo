# Timer Resolution

[English](README.md) · **Français** · [日本語](README.jp.md) · [中文](README.zh-CN.md)

Un service Windows qui garde le minuteur du système à sa résolution la plus fine (en général 0,5 ms au lieu de 15,6 ms), en permanence ou seulement pendant que certains programmes tournent.

Ouvrir un terminal **en administrateur** dans le dossier `Timer Resolution` :

```
timer_resolution.exe install     installe le service et le démarre
timer_resolution.exe uninstall   arrête le service et le retire
timer_resolution.exe status      affiche la résolution et l'état du service
```

- **Windows 11** : redémarrer une fois après l'installation, si `install` le demande. Il active un réglage du registre sans lequel la résolution n'atteindrait pas les jeux.
- **Pour certains programmes seulement** : les lister dans `processes.txt`, un par ligne (`jeu.exe`). Une liste vide vaut en permanence. Les changements s'appliquent aussitôt.
- **Dossier déplacé** : relancer `install`.
- **Mise à jour** : lancer `timer_resolution_updater.bat` en administrateur. `processes.txt` est conservé.

## Licence

Gratuit pour un usage personnel et non commercial : voir [LICENSE](../LICENSE) (en anglais). À télécharger uniquement depuis les [releases](https://github.com/Nyaldee/nyaruhodo/releases). [Claude](https://claude.com), l'IA d'Anthropic, a contribué au code.
