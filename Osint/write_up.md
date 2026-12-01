# Write-up TryHackMe – Letter (OSINT)

**Catégorie :** OSINT / recherche historique · **Difficulté :** facile · **Format du flag :** `THM{Nom_Prénom_âge}`

## 1. Énoncé

Un facteur trouve une lettre abîmée par l'eau, jugée perdue par ses collègues. À l'intérieur : une coupure de journal déchirée et un mot manuscrit. L'objectif est de retrouver le **nom complet** et l'**âge** de la personne mentionnée dans la note.

Questions :

1. Quel est le code postal de l'adresse de livraison ?
2. Quel est le drapeau ?

## 2. Fichiers fournis

- `letter.png` : enveloppe « Lettre Verte » de La Poste.
- `Newspaper_clipping.png` : coupure de presse.
- La note manuscrite d'Audette, adressée à « Édouard ».

## 3. Analyse des indices

### 3.1 L'enveloppe

- Enveloppe française (« Lettre Verte », La Poste), fortement dégradée : le bas de l'adresse est troué et l'encre a coulé.
- Lisible : « Edouard G. » (nom de famille tronqué) et **« SNSM »** (Société nationale de sauvetage en mer).
- Le numéro, la rue, le code postal et la ville sont illisibles.
- Le cadre « Expéditeur » est vide.

### 3.2 La coupure de journal

- Titre du journal : ***L'Ouest-Éclair***, quotidien républicain de Rennes, 20 centimes.
- Titres lisibles : « L'œuvre urgente », « Une catastrophe sur le… du Finistère », « Amundsen a-t-il atteint le pôle Nord ? », « Les événements du Maroc : M. Herriot se déclare solidaire de M. Painlevé ».
- Amundsen, la guerre du Rif, Herriot et Painlevé placent le numéro à la **fin mai 1925**.
- Le titre mentionne le Finistère, donc un code postal en **29**.

### 3.3 La note

> Ton arrière-grand-père n'avait même pas l'âge de passer le permis quand il s'est distingué ce jour-là. Le benjamin de l'équipe, et certainement pas le moins courageux. Il serait si fier de te voir sur l'eau à ton tour.

Déductions :

- Un **sauvetage en mer** a eu lieu ce jour-là (SNSM, « sur l'eau »).
- L'arrière-grand-père a **survécu** (il a des descendants) et s'est **distingué**, donc il a probablement été décoré.
- Il était **le plus jeune de l'équipage** et mineur.

## 4. Résolution

### 4.1 Identifier l'événement

Recherche : *catastrophe Finistère canots de sauvetage mai 1925*. Elle mène au **naufrage de Penmarc'h du 23 mai 1925**.

- Deux barques de pêche (le « Saint-Louis » et le « Berceau de Saint-Pierre ») chavirent près de Kérity.
- Les canots de sauvetage de Kérity et de Saint-Pierre partent à leur secours et chavirent à leur tour.
- Bilan : 27 victimes (15 sauveteurs et 12 marins).
- Deux bateaux de pêche présents sur place, l'« Arche d'Alliance » et le « Gérard Samuel », sauvent 10 hommes.

### 4.2 Question 1 : le code postal

L'adresse étant illisible, le code postal est **déduit**. Le naufrage s'est produit à Penmarc'h et la SNSM y a une station. Le code postal de Penmarc'h est :

**`29760`**

### 4.3 Question 2 : la personne

1. Les noyés ne conviennent pas, car l'arrière-grand-père a des descendants. Le plus jeune des 27 morts avait 18 ans et n'était pas un sauveteur décoré.
2. Les rescapés distingués sont les équipages du « Gérard Samuel » et de l'« Arche d'Alliance ».
3. Les archives locales sur la catastrophe (Annales du sauvetage, presse de 1925) donnent l'équipage de l'**Arche d'Alliance** :
   - patron François-Joseph-Marie Larnicol ;
   - Guillaume-Marie Gourlaouen, 51 ans ;
   - Sébastien Le Corre, 41 ans ;
   - Pierre Gourlaouen, 31 ans ;
   - François-Marie Pochic, 20 ans ;
   - Thomas-Yves Tanter, 20 ans ;
   - **Yves-Marie Gourlaouen, 15 ans, mousse**.
4. Yves-Marie Gourlaouen est le **benjamin** de l'équipage. Il a reçu une **médaille d'argent de 2ᵉ classe**. Son nom correspond au « G. » de « Édouard G. ».
5. Un détail à noter : *L'Ouest-Éclair* du 9 juin 1925 le donnait par erreur à 25 ans. Les archives corrigent : il est né en 1910, donc **15 ans**.

### 4.4 Flag

Format demandé : première lettre du nom et du prénom en majuscule.

**`THM{Yves-Marie_Gourlaouen_15}`**

## 5. Méthodologie à retenir

1. **Inventorier** ce qui est lisible sur chaque document (nom, sigle, titres).
2. **Dater** le document avec des événements connus (Amundsen, Painlevé, Herriot).
3. **Croiser** le lieu (Finistère) et le contexte (SNSM, sauvetage) pour identifier l'événement.
4. **Utiliser le texte de la note** comme filtre : survivant, benjamin, mineur, distingué.
5. **Vérifier** dans des sources primaires ou locales (archives du sauvetage, presse d'époque) et pas seulement dans des résumés.
6. **Se méfier des erreurs de la presse** : l'âge a été corrigé par rapport à l'article d'origine.

## 6. Sources

- Mairie de Penmarc'h, discours de commémoration du centenaire du naufrage du 23 mai 1925 (liste des équipages et bilan).
- Association Papa Poydenot, page « Le drame de 1925 » (témoignage d'Yves Gourlaouen, mousse de l'Arche d'Alliance).
- KBC Penmarch, pages « La catastrophe du 23 mai 1925 » selon les Annales du sauvetage et selon la presse locale (équipage, âges, médailles).

## 7. Réponses

| Question | Réponse |
|---|---|
| Code postal | `29760` |
| Flag | `THM{Yves-Marie_Gourlaouen_15}` |

*Remarque : le code postal n'est pas lisible sur l'enveloppe. Il est déduit du contexte (station SNSM de Penmarc'h).*