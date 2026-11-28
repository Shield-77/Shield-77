# État technique de SHIELD / Project status

Relevé documentaire du 28 novembre 2026. Ce document distingue les releases annoncées, les sources publiques et les vérifications encore nécessaires. Il ne constitue ni une certification de sécurité ni un audit juridique. Les versions peuvent évoluer : consulter chaque dépôt et ses releases.

## Versions et sources

| Projet | Release annoncée | État du source public / point à vérifier |
|---|---|---|
| DJ Lite | v1.7.6 | Makefile v1.7.4 ; synchronisation nécessaire. |
| DJ Standard | v1.0.38 | Makefile v1.0.36 ; synchronisation nécessaire. |
| DJ Lite Web | 1.43 | HTML et scripts de tests publics ; tests réels prolongés à compléter. |
| MP3 Downloader | v1.10 | Source disponible ; provenance des dépendances statiques et correspondance avec le CIA à établir. |
| Radio | v2.0.11 | Source annoncé v2.0.11 ; validation par le créateur indiquée dans le README. |
| Online Archive | v0.2.4 | Archive source candidate 0.2.1 ; synchronisation et validation réseau sur console nécessaires. |
| Theme Maker | v0.3.5 | Archive source historique v0.2.11 ; correspondance exacte du code public avec le dernier CIA/3DSX à vérifier. |
| Theme Music Extractor | v1.0.5 | Source annoncé v1.0.5. |
| Online Art | v0.1.9 | Source C public ; stéréoscopie et comportement réseau à valider sur matériel. |
| MP4 Player | v1.1.11 | Source annoncé v1.1.11 ; FFmpeg et reproductibilité à vérifier. |
| Optimised Converter | v1.6.3 | Source annoncé v1.6.3 ; FFmpeg et reproductibilité à vérifier. |
| Photo | v0.1.2 (tag v1) | Documentation disponible ; correspondance exacte source/binaire à vérifier. |
| Updater | 1.1.26 | Makefile CIA interne 28, release annoncée interne 30 ; archive 1.1.24. Synchronisation prioritaire. |
| Checker | v1.1.0 | Source et archive de release annoncés v1.1.0. |

Les indications « source annoncé » proviennent des README, pas d'une recompilation indépendante.

## Priorités de maintenance

1. Retrouver les sources exactes correspondant aux binaires publiés, documenter les écarts de ressources et publier des versions reconstruites avec des dépendances traçables. Ne pas simplement changer le numéro de version d'un ancien code.
2. Pour les trois projets utilisant les archives FFmpeg historiques, identifier la révision, les options de configuration, les licences effectivement applicables et les sources correspondantes, puis reconstruire dans un environnement contrôlé. Voir [LICENSING_STATUS.md](https://github.com/Shield-77/Shield-MP3-downloader/blob/main/LICENSING_STATUS.md). Vérifier également les droits de redistribution des ressources intégrées aux CIA. Si la conformité d'un binaire ne peut pas être établie, envisager de suspendre sa distribution jusqu'à correction.
3. Prioriser Updater : tests de téléchargements interrompus, fichiers invalides, identifiants de titre, vérifications TLS, empreintes et confirmations. Une empreinte publiée par la même source ne constitue pas une signature indépendante.
4. Recueillir des retours sur Old 3DS et 2DS, avec version exacte, résultat attendu et observé. Les tests de laboratoire ou de compilation ne remplacent pas les tests sur console.
5. Étudier une bibliothèque audio commune pour DJ Lite et Standard sans modifier leurs interfaces ni sacrifier leur compatibilité. Conserver la distribution HTML autonome du lecteur Web.

## Signaler un problème

Utiliser les Issues du dépôt concerné si elles sont ouvertes. Indiquer l'application, sa version, le modèle de console ou navigateur, les étapes de reproduction, le résultat et les éventuels journaux non sensibles. Ne pas publier de jetons OAuth, identifiants personnels ou données privées.

English summary: source availability does not prove that the latest binaries match the public code. The priorities are matching source releases, dependency and asset licensing, updater verification and independent hardware tests. No independent audit or reproducible build is claimed here.
