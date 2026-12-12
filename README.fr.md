# rtwn8723be-netbsd

[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md)

Pilote expérimental et mise en service du Realtek RTL8723BE sous NetBSD.

La configuration privée du noyau et les deux outils de compilation native
vérifient les mêmes 49 fichiers source C distincts, dont `rtwn8723be_dm.c`.
Les configurations privées du noyau RTL excluent `i915drmkms` pour vérifier
la compilation du pilote Wi-Fi indépendamment du pilote graphique.

## Fichiers du projet

- [STATUS.md](STATUS.md)
- [CHANGELOG.md](CHANGELOG.md)
- [src](src)
- [tests](tests)

[Instructions complètes et plateformes](README.md)
