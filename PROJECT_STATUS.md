# État technique de SHIELD / Project status

Relevé documentaire du 28 novembre 2026. Ce document distingue les releases, les sources publiques et les correspondances effectivement vérifiées. Il ne constitue ni une certification de sécurité ni un audit juridique. Les versions peuvent évoluer : consulter chaque dépôt et ses releases.

## Versions et sources

| Projet | Release annoncée | État du source public / point à vérifier |
|---|---|---|
| DJ Lite | v1.7.6 | Source C et Makefile synchronisés depuis le projet local dont le CIA est identique à celui de la release ; visuels et audio privés non ajoutés. |
| DJ Standard | v1.0.38 | Source C et Makefile synchronisés depuis le projet local dont le CIA est identique à celui de la release ; son de bannière différent non ajouté. |
| DJ Lite Web | 1.43 | Projet distinct, hors de cette maintenance. |
| MP3 Downloader | v1.10 | Source disponible ; provenance des dépendances statiques et correspondance avec le CIA à établir. |
| Radio | v2.0.11 | Source C public annoncé v2.0.11 ; aucun CIA local identique retrouvé pour confirmer les octets du programme. |
| Online Archive | v0.2.4 | Sources, en-têtes, dépendances et tests synchronisés. Le contenu interne du CIA local et de la release présente les mêmes empreintes ExeFS et RomFS ; l'enveloppe CIA diffère. |
| Theme Maker | v0.3.5 | Source local v0.3.5, licences et laboratoire synchronisés ; CIA local identique à la release (version interne 1031). L'archive source v0.2.11 reste historique. |
| Theme Music Extractor | v1.0.5 | Source public et CIA local vérifiés ; CIA local identique à la release. |
| Online Art | v0.1.9 | Source C public annoncé v0.1.9 ; correspondance binaire exacte non vérifiée. La v0.2.0 locale reste hors publication. |
| MP4 Player | v1.1.11 | Source C++ synchronisé depuis le projet local dont le CIA est identique à la release ; provenance FFmpeg à établir. |
| Optimised Converter | v1.6.3 | CIA local identique à la release ; source C public correspondant, avec Makefile portable ; provenance FFmpeg à établir. |
| Photo | v0.1.2 (tag v1) | CIA local identique à la release ; source public fonctionnellement équivalent, avec un chemin d'inclusion adapté au dépôt. |
| Updater | 1.1.26 | CIA local identique à la release ; source C, Makefile et icône d'Online Archive synchronisés ; musiques et fanart privés non ajoutés. |
| Checker | v1.1.0 | Source C et archive source de release publics ; aucune correspondance par empreinte CIA locale établie. |

« Source annoncé » signifie que le dépôt et sa documentation indiquent cette version ; ce n'est pas une preuve de compilation reproductible. Les empreintes CIA identiques établissent la correspondance du fichier local et du fichier publié, sans prouver à elles seules que chaque dépendance externe a été construite à partir des sources indiquées.

## Licences, crédits et ressources

Les dépôts conservent leurs propres licences : GPLv3 ou ultérieure, GPLv3 seule, MIT, ainsi que les notices propres à leurs composants tiers. Les sources FAAD2, cJSON, dr_libs, minimp3, minimp4 et stb utilisées par Online Archive sont publiées avec leurs mentions et licences disponibles. Les ressources privées dont les droits de redistribution ne sont pas établis restent dans les dossiers locaux et ne sont pas ajoutées aux dépôts publics. Un crédit seul ne vaut pas autorisation de redistribution.

Pour MP3 Downloader, MP4 Player et Optimised Converter, les six archives FFmpeg locales ont des empreintes documentées dans [LICENSING_STATUS.md](https://github.com/Shield-77/Shield-MP3-downloader/blob/main/LICENSING_STATUS.md). La correspondance de ces archives avec les sources, les options de compilation et les CIA distribués reste inconnue. Les notices actuelles ne certifient pas la conformité des binaires. L'éventuelle mise en conformité des binaires et de leur distribution doit faire l'objet d'une intervention séparée.

## Priorités de maintenance

1. Confirmer les correspondances binaires encore incertaines pour Radio, Online Art et Checker. Conserver les écarts de ressources signalés dans les dépôts.
2. Établir la provenance de FFmpeg et les droits des ressources intégrées aux CIA, avant toute affirmation de conformité ou de reproductibilité. Voir [les consignes FFmpeg](https://ffmpeg.org/legal.html).
3. Prioriser Updater : tests de téléchargements interrompus, fichiers invalides, identifiants de titre, vérifications TLS, empreintes et confirmations. Une empreinte publiée par la même source ne constitue pas une signature indépendante.
4. Recueillir des retours sur Old 3DS et 2DS, avec version exacte, résultat attendu et observé. Les tests de laboratoire ou de compilation ne remplacent pas les tests sur console.
5. Étudier, lors d'un projet distinct, une bibliothèque audio commune pour DJ Lite et Standard sans modifier leurs interfaces ni sacrifier leur compatibilité. Conserver la distribution HTML autonome du lecteur Web.

Cette maintenance des dépôts n'a modifié aucun code fonctionnel local, CIA, QR code ou release et n'a lancé aucune recompilation.

## Signaler un problème

Utiliser les Issues du dépôt concerné si elles sont ouvertes. Indiquer l'application, sa version, le modèle de console ou navigateur, les étapes de reproduction, le résultat et les éventuels journaux non sensibles. Ne pas publier de jetons OAuth, identifiants personnels ou données privées.

English summary: source availability does not by itself prove that the latest binaries match the public code. Exact local/release CIA matches were confirmed for several projects, including Theme Maker v0.3.5. FFmpeg binary provenance remains unresolved. This repository maintenance did not change app behavior or release files.
