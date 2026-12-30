# Auditer avec le DQE

La grille d'audit qui suit passe un projet numérique au crible des 8+1 Lois. Chaque Loi y pose quelques questions de diagnostic et propose ses leviers, des pistes d'action et non les réglages du poste de pilotage. 2 usages, selon le temps dont vous disposez : la lecture des seules questions, qui suffit à faire apparaître ce que personne n'avait regardé, et la notation de 0 à 5 sur chaque Loi, qui donne le profil du projet et permet de le comparer avec lui-même, 6 mois plus tard.

Elle se prête aussi à l'usage que ce livre revendique : confiez-en le texte à un assistant, avec ce que vous savez de votre projet, et, après y avoir répondu vous-même, demandez-lui d'y répondre à son tour pour voir ce qu'il trouve. Vous garderez la décision, il tiendra la liste. Avant de lui confier votre projet, retirez-en les noms : la section « [Interroger ce livre avec une IA](https://github.com/remirosinski/qed/blob/main/md/fr-quantum-expansive-design-qed.md#passage-interroger_ce_livre_avec_une_ia) » dit quoi garder chez vous.

## Loi 0 : l'intention d'abord
*Tout part d'une intention, avant le moindre écran. La confiance se conçoit dès l'origine.*

Questions
- L'intention est-elle écrite avant la première maquette ?
- Sait-on pourquoi le produit existe, et pour qui, avant de choisir la solution ?
- La confiance est-elle conçue dès le départ ?

Leviers
- Formuler l'intention et le problème avant toute interface.
- Distinguer ce qu'on sait de ce qu'on suppose.

## Loi 1 : le fond et la forme, ensemble
*Le fond et la forme sont inséparables. Le design et le code aussi.*

Questions
- Le design et le code sont-ils pensés ensemble ?
- Une décision d'interface connaît-elle son coût de fabrication, et un choix de code son effet sur l'interface ?
- La dette d'expérience est-elle nommée et choisie ?

Leviers
- Langage commun design ↔ développement (tokens, système partagé).
- Décider la dette en connaissance de cause, la rembourser à chaque itération.
- Rendre le refus, la désinscription et la résiliation aussi simples que l'accord, l'inscription et l'abonnement.

## Loi 2 : l'influence du contexte
*Le contexte change tout ce qu'on vit d'une interface. Une bonne expérience s'adapte, et reste utilisable quand les conditions se dégradent.*

Questions
- L'expérience répond-elle au contexte observable (lieu, moment, appareil, réseau, culture) plutôt qu'à un utilisateur moyen ?
- Le produit reste-t-il utilisable quand le réseau est lent ou que l'attention est prise ailleurs ?
- Le produit s'en tient-il au contexte qu'il peut observer, sans deviner un état intérieur ?

Leviers
- Concevoir les cas dégradés comme des cas premiers.
- S'appuyer sur l'observable, pas sur l'inférence fragile.

## Loi 3 : la cohérence à toutes les échelles
*Les mêmes motifs se répètent du détail au système. Certaines couches évoluent vite, d'autres lentement.*

Questions
- Les motifs sont-ils cohérents du composant au système entier ?
- Sait-on ce qui peut changer vite et ce qui doit rester stable ?
- Un changement local respecte-t-il le système entier ?

Leviers
- Cohérence par motifs réutilisables.
- Séparer les couches rapides des couches lentes, respecter chaque rythme.

## Loi 4 : l'accès pour tous
*L'expérience s'adresse à des humains très divers, et désormais à des machines. Les humains d'abord.*

Questions
- Sait-on qui ce design exclut (handicap, contexte, culture) ?
- Les moteurs, assistants et agents peuvent-ils lire, citer et utiliser le produit ?
- Quand une IA agit, sait-on qui décide et qui en répond ?

Leviers
- Rendez d'abord le produit accessible aux personnes. Ce que vous ferez ensuite pour les machines leur profitera aussi.
- Architecture de responsabilité : réversibilité, traçabilité, permissions selon le rôle de l'IA.

## Loi 5 : le souvenir
*On retient le pic et la fin. L'émotion fait la mémoire.*

Questions
- Le pic et la fin de l'expérience sont-ils conçus ?
- La résonance recherchée sert-elle l'utilisateur, sans le retenir contre son intérêt ?
- La machine avoue-t-elle ce qu'elle ne sait pas, plutôt que de flatter ou d'inventer ?

Leviers
- Soigner les moments de bascule (onboarding, fin, réussite).
- Assumer ses limites, ménager des pauses, inviter à aller voir ailleurs.
- Passer chaque procédé de persuasion au test de la vitre : marcherait-il encore si la personne le voyait, et pourrait-elle alors y résister ?

## Loi 6 : l'adaptation continue
*Un produit vivant reste ouvert. Il apprend et se renouvelle, sans jamais désorienter celui qui s'en sert.*

Questions
- Le produit apprend-il sans désorienter celui qui l'utilise ?
- L'adaptation suit-elle des règles que l'équipe maîtrise ?
- L'utilisateur garde-t-il ses repères quand tout change autour de lui ?

Leviers
- Adaptation gouvernée : règles explicites, repères stables.
- Faire évoluer sans casser la carte mentale de l'utilisateur.

## Loi 7 : le réseau vivant
*Aucun produit n'existe seul. La sobriété est un acte de design.*

Questions
- Connaît-on les effets du produit sur son écosystème et sur les autres produits ?
- Le coût énergétique est-il arbitré, notamment pour les traitements agentiques ?
- Ce qu'on gagne en cycles de travail est-il mis en regard de l'énergie qu'il coûte ?

Leviers
- Penser les effets de réseau et les externalités comme partie du livrable.
- Arbitrer explicitement le coût en énergie.

## Loi 8 : l'interface qui s'efface
*Au sommet de son art, l'interface s'efface. Mais l'invisible doit rester compréhensible et sous contrôle.*

Questions
- Ce qui s'efface reste-t-il compréhensible pour l'utilisateur ?
- L'utilisateur garde-t-il la main sur ce qui se décide sans lui ?
- L'effacement allège-t-il l'exécution sans cacher la décision ?

Leviers
- Rendre visible l'essentiel de ce qui agit en coulisse.
- Préserver le contrôle et la possibilité de reprendre la main.

---

## Le graphe radar des 8+1 Lois

Noter une Loi, c'est la situer sur une échelle de 0 à 5, la même pour les 8+1 Lois. Chaque note décrit ce que l'équipe fait vraiment :

- 0 : personne n'y a pensé.
- 1 : on en parle, rien n'est fait.
- 2 : c'est fait, parfois.
- 3 : c'est fait, et vérifié une fois.
- 4 : c'est tenu dans la durée.
- 5 : c'est tenu, mesuré, et la mesure a déjà changé une décision.

La note ne dit pas si la réponse est bonne. Elle dit jusqu'où l'équipe s'est occupée de la question. Pour noter une Loi, prenez ses 3 questions une par une. Pour chacune, cherchez qui se l'est posée, ce qui a été fait, et ce qui le prouve, un document, un écran, un chiffre. Placez-la ensuite sur l'échelle. La Loi prend la note de sa question la plus faible. On ne fait pas de moyenne : une question à 1 ne se rattrape pas avec 2 questions à 5. Une question qui en pose plusieurs prend la note de sa partie la plus faible. Une question sans objet pour votre produit se barre, et ne compte pas.

**Un exemple, la Loi 0 du portail de réservation de salles** (l'exemple du radar et de la page de décision). L'intention est-elle écrite avant la première maquette ? Oui, une note de cadrage datée, relue à chaque version : c'est tenu dans la durée, 4. Sait-on pourquoi le produit existe, et pour qui, avant de choisir la solution ? Les plaintes de l'accueil sont comptées chaque mois, et ce chiffre a déjà fait abandonner une fonction : 5. La confiance est-elle conçue dès le départ ? Les données gardées sont listées depuis le début, et la liste est revue à chaque version : 4. La Loi 0 vaut donc 4, la note de sa question la plus faible. On la reporte sur l'axe de la Loi 0 du radar.

Un second exemple, la Loi 4 du même portail. Sait-on qui le portail exclut ? Une réservation a échoué au clavier, on en parle, rien n'est corrigé, donc 1. Les assistants peuvent-ils lire le portail ? Les balises sont propres, vérifiées une fois, donc 3. Aucune IA n'agit dans le portail, et la troisième question se barre. La Loi 4 vaut 1.

Une dernière règle tient l'échelle honnête. Ce que vous supposez sans pouvoir le montrer reste une supposition, et la note s'arrête là. Une note sans observation ne dépasse pas 2.

**Vous auditez de l'extérieur ?** Ce que vous pouvez faire et voir vous-même dans l'application compte comme une observation : un geste réussi ou raté, une attente chronométrée, un écran capturé. Ce qui demande l'équipe reste supposé, et ne dépasse pas 2. Le radar dit alors ce que vit l'utilisateur, pas ce que l'équipe a voulu. Les 9 gestes de « [Auditer sans l'équipe (de l'extérieur)](https://github.com/remirosinski/qed/blob/main/md/fr-quantum-expansive-design-qed.md#auditer-sans-léquipe-de-lextérieur) » donnent un essai par Loi, et la façon de lire l'échelle sans l'équipe.

Reportez ensuite les 9 notes. Sur le radar, chaque Loi a son axe : marquez la note sur l'axe, puis reliez les 9 points. La forme dessine la signature du projet, et les creux montrent où agir d'abord. Si une IA a ouvert le projet et noté de son côté, tracez sa ligne d'une autre couleur : un écart de 2 crans ou plus se discute, et l'on retient la plus basse des 2 notes tant qu'on n'est pas allé voir. Si elle n'a eu que votre description, gardez ses objections, pas sa ligne. Dans l'exemple des pages à imprimer, l'IA est un agent qui a ouvert le code et les écrans du portail.

Le radar n'est pas une note globale : 2 projets au total proche peuvent avoir des forces et des faiblesses opposées. On lit les creux, pas la moyenne. Viser 5 partout n'est pas un but. Un produit choisit les Lois qui comptent pour lui, selon son public, son coût, ses délais ou la réglementation : un outil interne utilisé par 10 experts n'a pas les exigences d'un service public. Ce qui compte, c'est de savoir pourquoi une note reste basse, et de l'avoir choisi. Les autres échelles du livre ne se confondent pas avec celle-ci. Les leviers du poste de pilotage, comme votre pratique d'une IA agentique, se situent à un palier nommé : on les classe, on ne les note pas. L'Index de Vertu, sur 100, est un indicateur que l'on mesure, pas un réglage.

### **Ce livre, dans tous ses formats**

Cette édition française est disponible librement, pour les humains comme pour leurs assistants. Le plus léger est le Markdown. Voici les 3 formats :

* **PDF** (17 Mo) : https://github.com/remirosinski/qed/blob/main/pdf/fr-quantum-expansive-design-qed.pdf

* **EPUB** (3 Mo) : https://github.com/remirosinski/qed/blob/main/epub/fr-quantum-expansive-design-qed.epub

* **Markdown** (0,7 Mo), pour la lecture et l'interrogation par une IA : https://github.com/remirosinski/qed/blob/main/md/fr-quantum-expansive-design-qed.md

Référence quantique du livre : **ECU-R-202612292005-DQE**

C'est le numéro de cette version : le sigle de l'équation du livre, la date et l'heure, puis le sigle de la méthode.
