# SHIELD

*Free software, old hardware, questionable planning.*

Je suis un lycéen passionné d'informatique, de hardware, de jeux vidéo et de homebrew.

Je développe des applications gratuites pour Nintendo 3DS ainsi que des projets Web fonctionnant directement dans le navigateur, avec l'assistance de ChatGPT et d'OpenAI Codex.

J'aime particulièrement trouver de nouvelles utilisations au matériel que je possède déjà. Surtout quand ce matériel est censé être trop vieux ou trop peu performant pour faire quelque chose d'intéressant.

[État technique et maintenance des projets](PROJECT_STATUS.md)

## L'écosystème SHIELD

### Audio

| Application | Description |
| --- | --- |
| [SHIELD DJ Lite](https://github.com/Shield-77/Shield-DJ-Lite) | Lecteur audio 3DS avec effets DSP en temps réel. À l'origine de tout ce bazar. |
| [SHIELD DJ Standard](https://github.com/Shield-77/Shield-DJ-standard-) | Une interface graphique plus élaborée, avec un vinyle animé. |
| [SHIELD DJ Lite Web](https://github.com/Shield-77/Shield-DJ-Lite-Web) | Studio audio HTML entièrement local, avec effets et visualisations. |
| [SHIELD MP3 Downloader](https://github.com/Shield-77/Shield-MP3-downloader) | Téléchargement de pistes audio autorisées, basé sur FourthTube. |
| [SHIELD Radio](https://github.com/Shield-77/Shield-Radio-3DS) | Lecteur de radios Internet pour 3DS. |
| [SHIELD Online Archive](https://github.com/Shield-77/Shield-Online-Archives) | Exploration expérimentale d'archives audio. |

### Multimédia

| Application | Description |
| --- | --- |
| [SHIELD MP4 Player](https://github.com/Shield-77/Shield-MP4-Player) | Lecteur vidéo optimisé pour Old 3DS. |
| [SHIELD Photo](https://github.com/Shield-77/Shield-Lecteur-d-images-2d-3d) | Lecteur d'images 2D et stéréoscopiques. |
| [SHIELD Optimised Converter](https://github.com/Shield-77/Shield-Optimised-MP4-Converter-) | Convertisseur multimédia adapté aux contraintes de la 3DS. |

### Personnalisation et utilitaires

| Application | Description |
| --- | --- |
| [SHIELD Theme Maker](https://github.com/Shield-77/Shield-Theme-Maker) | Création de thèmes directement sur 3DS, sans PC. |
| [SHIELD Theme Music Extractor](https://github.com/Shield-77/Shield-Theme-Music-Extractor) | Extraction et lecture des musiques de thèmes. |
| [SHIELD Online Art](https://github.com/Shield-77/Shield-Online-Art) | Galerie expérimentale d'illustrations avec affichage stéréoscopique. |
| [SHIELD Updater](https://github.com/Shield-77/Shield-Updater) | Installation et mise à jour des applications SHIELD. |
| [SHIELD Checker](https://github.com/Shield-77/Shield-Checker) | Informations système et aide au diagnostic. |

### Projets Web

| Projet | Description |
| --- | --- |
| [SHIELD OS](https://github.com/Shield-77/Shield-Web-OS) | Environnement de bureau HTML autonome avec des applications bureautiques et multimédias. |
| [SHIELD Splat Concerts](https://github.com/Shield-77/SHIELD_Splat_Concerts) | Concerts interactifs en 3D dans le navigateur. |

## Comment SHIELD est né

À la base, je voulais juste écouter de la musique sur mon Samsung Galaxy A16.

Mais mon téléphone avait apparemment décidé que, même avec des écouteurs filaires, je devais partager mes goûts musicaux avec l'ensemble des transports en commun.

À des moments complètement random, le son basculait sur les haut-parleurs à fond. De véritables jumpscares musicaux.

Bruh, je voulais écouter du Splatoon tranquillement, pas organiser un concert des Squid Sisters dans le bus. 💀

J'ai donc commencé à m'intéresser à ma Old 3DS. Une console de 2011 avec 128 Mo de RAM et un ARM11 à 268 MHz.

Si elle pouvait lire mes MP3 correctement, pourquoi ne pas en profiter pour ajouter du pitch, des basses, des filtres et de la réverbération ?

C'est comme ça qu'est né SHIELD DJ Lite.

Puis j'ai voulu lire des vidéos, afficher des images, créer des thèmes, écouter des radios et développer d'autres outils pour cette console.

Maintenant, j'ai tout un écosystème à maintenir parce que mon Samsung ne savait pas garder sa sortie audio sur mes écouteurs.

Merci Samsung, j'imagine.

## Mon matériel

Je n'ai pas spécialement besoin du dernier processeur ou de la dernière carte graphique pour développer mes applications. En revanche, j'ai besoin de savoir si elles fonctionnent correctement sur du matériel accessible.

### HP Pavilion 15 Gaming

| Composant | Configuration |
| --- | --- |
| CPU | Intel Core i5-8300H |
| GPU | NVIDIA GTX 1050, 2 Go de VRAM |
| GPU intégré | Intel UHD Graphics 630 |
| RAM | 16 Go DDR4 |
| Stockage | SSD et disque dur de 1 To |

Mon PC le plus performant, acheté d'occasion sur Leboncoin.

Avant d'imaginer un magnifique setup gaming, il faut préciser l'état de la machine.

La batterie était défectueuse, le chargeur non officiel de 70 W était insuffisant et le PC n'avait initialement que 8 Go de RAM. Les problèmes de charnières et de fixations de l'écran sont également venus s'ajouter à la liste.

À un moment, la dalle du PC était littéralement fixée au mur, séparée du reste de l'ordinateur.

Aujourd'hui, j'utilise principalement un écran portable Verbatim. Le Pavilion est devenu une sorte de PC semi-fixe, et un haltère de chez Action a même trouvé une utilité dans mon installation.

Ce PC m'a notamment permis de jouer à Stormworks, un jeu auquel je rêvais de jouer depuis longtemps. Il me sert également pour les compilations et les projets les plus exigeants de SHIELD.

Je tiens à le conserver. Je n'ai pas forcément le budget pour remplacer un ordinateur dès qu'une pièce commence à lâcher.

### Thomson Ultra Lite N14C4SL128

| Composant | Configuration |
| --- | --- |
| CPU | Intel Celeron N4020 |
| GPU | Intel UHD Graphics 600 |
| RAM | 4 Go |
| Stockage | 128 Go |
| Refroidissement | Passif, sans ventilateur |
| Système | Windows 10 |

Cet ordinateur m'a été offert.

Un Celeron N4020 avec 4 Go de RAM et un refroidissement passif. Autant dire que ce n'est pas la machine idéale pour lancer quinze applications simultanément.

Mais justement, c'est devenu ma machine de référence pour tester l'optimisation de mes projets Web.

**Off Da Hook atteint 60 FPS en 600p lors de mes essais sur ce Thomson.** Je regarde évidemment le compteur FPS, mais je vérifie aussi moi-même la fluidité du rendu.

La GTX 1050 de mon Pavilion pourrait masquer certaines mauvaises optimisations. Le Thomson, lui, ne va clairement pas me faire ce cadeau.

J'ai également remplacé Windows 11 par Windows 10, ce qui a considérablement amélioré la réactivité de mon exemplaire. Quelques problèmes de pilotes subsistent, notamment pour l'audio intégré.

Il me sert aujourd'hui de terminal pour Codex, de station audio avec SHIELD DJ Lite Web et de machine de test pour mes projets 3D.

Finalement, je suis plutôt content d'avoir un PC aussi peu performant.

### ASUS Chromebook CM14

| Composant | Configuration |
| --- | --- |
| CPU | MediaTek Kompanio 540 |
| GPU | Mali-G57 MC2 |
| RAM | 8 Go LPDDR5X |
| Stockage | 128 Go |
| Écran | 1920 × 1200 |
| Système | ChromeOS |

Un ordinateur fourni dans le cadre de ma scolarité.

8 Go de RAM, une bonne autonomie, un écran plutôt sympa et suffisamment de puissance pour faire tourner pas mal de choses.

Maintenant, essayez de changer le fond d'écran.

Bonne chance.

Les restrictions administratives limitent énormément les applications disponibles. Puisque Chrome reste accessible, j'ai commencé à développer des applications HTML autonomes.

C'est de cette situation que sont nés SHIELD DJ Lite Web, puis SHIELD OS.

SHIELD OS rassemble notamment un traitement de texte, un éditeur de diaporamas, un studio audio et différents utilitaires dans un environnement de bureau fonctionnant directement dans le navigateur.

Pas besoin d'installer quoi que ce soit ni de modifier ChromeOS.

Merci les heures de trou dans l'emploi du temps, au passage.

### Old Nintendo 3DS

| Composant | Configuration |
| --- | --- |
| CPU | ARM11, environ 268 MHz |
| RAM | 128 Mo |
| Écran supérieur | 400 × 240 par vue |
| Écran inférieur | 320 × 240, tactile |
| Environnement | Luma3DS |

Ma principale console de développement et de test pour les homebrews 3DS.

Je développe volontairement en priorité pour les anciens modèles. Si une fonctionnalité peut tourner correctement sur Old 3DS, autant éviter de la réserver aux New 3DS.

Je préfère une vidéo en basse résolution qui tourne correctement à une magnifique vidéo qui transforme la console en diaporama.

Je possède également une Nintendo 2DS.

### Nintendo Wii U

Achetée d'occasion fin 2025, notamment pour profiter de mes jeux sans monopoliser une télévision.

Elle fonctionne aujourd'hui sous Aroma.

J'ai découvert une bonne partie de la scène homebrew grâce à cette console. Je l'utilise principalement pour jouer à Splatoon et expérimenter.

Et oui, j'ai volontairement acheté une Wii U en 2025.

## Portable U

Après avoir acheté une console de salon pour ne plus dépendre d'une télévision, je me suis dit que dépendre d'une prise secteur était également assez contraignant.

C'est comme ça qu'est né Portable U.

Le projet consiste à rendre ma Wii U transportable avec son GamePad, un écran portable Verbatim et une alimentation externe adaptée.

J'ai mesuré environ **2 h 36 d'autonomie** lors de sessions de Watch Dogs. De véritables sessions de jeu, pas deux heures passées dans le menu principal.

Cette autonomie dépend évidemment des conditions d'utilisation.

Il m'arrive même d'emporter ma Wii U au lycée pour jouer pendant mes périodes libres.

Une console de salon à la cafétéria. Tout va bien.

### Photos

- [Portable U, photo 1](https://github.com/user-attachments/assets/eb2cc989-785f-4dfe-9609-d8b33e280876)
- [Portable U, photo 2](https://github.com/user-attachments/assets/df926ff6-5bd2-41d2-ac4c-47c1d886b590)
- [Portable U, photo 3](https://github.com/user-attachments/assets/e9441422-c488-45e1-917e-18704f6fa816)

Portable U est un projet personnel, non commercial, et non un tutoriel de modification électrique.

## Mon expérience avec le homebrew

J'ai grandi avec la Xbox originale, la PlayStation 2, la Wii et la Nintendo 2DS.

J'ai commencé à découvrir sérieusement le homebrew vers décembre 2025 avec ma Wii U sous Tiramisu.

Avec quel ordinateur ? Aucun. J'utilisais mon téléphone Samsung.

J'ai rencontré pas mal de problèmes au début, notamment des installations instables et des fichiers qui n'étaient pas au bon endroit. J'ai dû recommencer plusieurs fois avant de comprendre correctement ce que je faisais.

Depuis, j'ai configuré gratuitement plus de sept consoles de la famille Nintendo 3DS et 2DS.

Uniquement des anciens modèles pour l'instant.

J'aime particulièrement les situations où quelque chose ne fonctionne pas comme prévu et où il faut comprendre pourquoi, plutôt que simplement suivre une procédure.

### Nintendo aujourd'hui

J'aime beaucoup certaines créations de Nintendo, mais nettement moins leur politique concernant les prix, l'émulation et les restrictions logicielles.

J'aimerais pouvoir développer mes propres applications sur une Switch sans avoir besoin de passer par des modifications matérielles.

Un lecteur MP3, un lecteur vidéo ou une calculatrice homebrew ne devraient pas être automatiquement assimilés au piratage.

Je comprends parfaitement la nécessité de protéger les jeux commerciaux. J'aimerais simplement que le développement indépendant bénéficie de davantage de liberté.

Et merci à Pretendo de continuer à faire vivre des services que Nintendo a arrêtés.

## Splatoon

J'ai découvert Splatoon simplement parce que je trouvais le nom du jeu stylé.

Pas de bande-annonce incroyable, pas de recommandation particulière. Juste un nom qui m'intriguait.

Les musiques du jeu ont ensuite indirectement participé à la création de SHIELD DJ et de mes autres applications audio.

### SHIELD Splat Concerts

Une idée qui m'est venue pendant une heure de trou au lycée.

Je voulais recréer l'expérience des concerts de Splatoon dans un navigateur, avec la possibilité de se déplacer librement, de regarder les chorégraphies et de profiter de la musique.

Deux projets sont actuellement proposés :

- **Squid Sisters Concert Remastered**
- **Off Da Hook**

Les performances sur le Chromebook et le Thomson sont particulièrement importantes pour moi.

Je préfère obtenir un rendu fluide en 600p plutôt que viser inutilement la 4K sur des machines qui ne sont pas faites pour ça.

Les builders utilisent les ressources locales fournies par l'utilisateur. Ils ne distribuent aucune copie des jeux, clé de déchiffrement ou ressource originale propriétaire.

Ces projets sont indépendants et ne sont pas affiliés à Nintendo.

## Et l'IA dans tout ça ?

Oui, j'utilise ChatGPT et OpenAI Codex.

Je ne vais pas prétendre avoir écrit personnellement chaque ligne de code de mes applications.

Je travaille sur la conception, les fonctionnalités, les interfaces, les expérimentations et les tests sur du véritable matériel.

Et contrairement à ce qu'on pourrait croire, utiliser une IA ne signifie pas que tout fonctionne du premier coup.

Il faut parfois passer beaucoup de temps à comprendre pourquoi une fonctionnalité ne fonctionne plus après une mise à jour censée justement la réparer. Il faut aussi comprendre beaucoup de types de formats, surtout pour des projets tels que Splat Concerts. Toutes ces idées viennent de mon imagination.

Marie qui chante pendant trente secondes sans ouvrir la bouche dans Squid Sisters Concert Remastered en est un excellent exemple.

Les tests réels restent donc essentiels.

L'utilisation de l'IA ne dispense pas non plus de respecter les licences et le travail des autres développeurs.

Quant au planning de SHIELD, il dépend généralement de mes idées, de mon temps libre et de ce qu'il reste du quota Codex.

(Bruh, avec mes 20 € de budget pour Codex : lundi, ajout d'une nouvelle fonctionnalité ; mardi, correction d'un bug de la fonctionnalité ; mercredi, re-correction de la correction qui a encore foiré ; et le reste de la semaine jusqu'à dimanche, j'attends que le quota revienne. J'aimerais bien avoir une formule intermédiaire entre Plus et Pro, parce qu'entre 20 € et 200 €, il y a genre un peu une différence, non ? 💀)

### STUDIO ROOM

Un de mes presets préférés dans SHIELD DJ Lite Web est né simplement en jouant avec les réglages de réverbération.

- Durée : 0,30 seconde.
- Couleur naturelle.
- Pré-délai : 0 ms.
- Mix : 100 %.

Après avoir expérimenté avec différents paramètres, j'ai trouvé une combinaison qui me plaisait particulièrement.

ChatGPT a ensuite intégré le réglage dans l'application.

Comme quoi, parfois, il suffit simplement de toucher quelques boutons.

## Pourquoi tout est gratuit ?

Je développe avant tout ces applications parce que j'en ai besoin, parce que je trouve l'idée intéressante ou parce que mon imagination doit se libérer. 😭

Si elles peuvent servir à d'autres personnes, pourquoi les garder pour moi ?

J'ai principalement grandi avec du matériel ancien ou acheté d'occasion. Je sais ce que c'est de vouloir jouer à un jeu sans avoir la machine nécessaire, ou de devoir continuer à utiliser un appareil malgré ses défauts. (Des années avec une Xbox One d'occasion incapable de rester connectée au Wi-Fi juste 30 secondes, je l'ai connu aussi. 💀 Et surtout les corruptions de données atroces après 3 000 h de Minecraft. 😭)

C'est aussi pour cette raison que je continue à développer pour Old 3DS (bientôt des plugins Wii U si j'y arrive) et à tester mes projets Web sur un Celeron N4020.

Je ne suis pas un développeur professionnel, juste un vibecoder qui fait ça par pure passion, sans but lucratif. (En même temps, quand tu vois des concerts de Splatoon en HTML, tu vois clairement que c'est parce que ça me plaît et pour rien d'autre. 😭)

J'apprends encore énormément de choses et mes applications ne sont évidemment pas exemptes de bugs.

Les contributions, suggestions et signalements de problèmes sont les bienvenus.

Je veux simplement profiter de mon matériel, expérimenter et partager ce que je développe.

## Remerciements

Merci aux équipes de devkitPro, Luma3DS, Aroma, Tiramisu, Pretendo et à tous ceux qui continuent à faire vivre les anciennes consoles.

Merci également aux auteurs des bibliothèques utilisées dans SHIELD. Les crédits et licences spécifiques sont disponibles dans les dépôts concernés.

Et merci aux personnes qui utilisent mes applications, proposent des idées et signalent des bugs.

---

**SHIELD | Free software, old hardware, questionable planning.**

**Team Callie.**
