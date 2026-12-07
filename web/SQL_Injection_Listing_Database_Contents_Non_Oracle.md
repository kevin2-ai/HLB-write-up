# SQL Injection Attack -- Listing the Database Contents on Non-Oracle Databases

**Plateforme :** PortSwigger Web Security Academy\
**Difficulté :** Practitioner\
**Catégorie :** SQL Injection -- UNION-based\
**Outil utilisé :** Burp Suite\
**Statut :** Solved

**Lien du laboratoire :**\
[SQL injection attack, listing the database contents on non-Oracle
databases](https://portswigger.net/web-security/learning-paths/sql-injection/sql-injection-examining-the-database-in-sql-injection-attacks/sql-injection/examining-the-database/lab-listing-database-contents-non-oracle)

------------------------------------------------------------------------

## 1. Présentation du laboratoire

Ce laboratoire présente une vulnérabilité SQL Injection située dans le
filtre de catégories des produits.

L'application utilise un paramètre `category` pour récupérer les
produits correspondant à une catégorie donnée. Cependant, ce paramètre
est vulnérable à une injection SQL.

Les résultats de la requête étant directement affichés dans la réponse
de l'application, il est possible d'exploiter cette vulnérabilité à
l'aide d'une attaque de type **UNION-based SQL Injection**.

L'application possède également une fonctionnalité de connexion. La base
de données contient une table regroupant les noms d'utilisateurs et
leurs mots de passe.

### Objectifs

-   Identifier le point d'injection SQL.
-   Déterminer le nombre de colonnes retournées par la requête initiale.
-   Identifier les colonnes compatibles avec les données textuelles.
-   Énumérer les tables de la base de données.
-   Identifier la table contenant les informations d'authentification.
-   Découvrir les noms des colonnes contenant les usernames et
    passwords.
-   Extraire les identifiants des utilisateurs.
-   Se connecter avec le compte `administrator`.

------------------------------------------------------------------------

## 2. Identification du point d'injection

La première étape consiste à identifier le paramètre vulnérable.

En naviguant sur l'application, j'ai sélectionné une catégorie de
produits. J'ai ensuite utilisé Burp Suite pour intercepter la requête
HTTP correspondante.

La requête interceptée contient notamment le paramètre :

``` http
GET /filter?category=Gifts HTTP/1.1
```

Le paramètre `category` est utilisé pour filtrer les produits affichés.

Pour vérifier si ce paramètre est vulnérable, j'ai ajouté une apostrophe
à sa valeur :

``` sql
Gifts'
```

Cette modification provoque une erreur du serveur.

Ce comportement constitue un premier indice indiquant que la valeur du
paramètre est probablement intégrée directement dans une requête SQL.

J'ai donc décidé de poursuivre l'analyse en utilisant une attaque
UNION-based SQL Injection.

------------------------------------------------------------------------

## 3. Détermination du nombre de colonnes avec ORDER BY

Avant d'effectuer une injection UNION, il est nécessaire de connaître le
nombre de colonnes retournées par la requête SQL initiale.

En effet, pour qu'une instruction `UNION SELECT` fonctionne, les deux
requêtes doivent retourner exactement le même nombre de colonnes.

Pour déterminer ce nombre, j'ai utilisé la clause `ORDER BY`.

### 3.1. Premier test

J'ai commencé avec le payload suivant :

``` sql
' ORDER BY 1-- -
```

La page se charge normalement.

Cela signifie que la première colonne existe.

### 3.2. Deuxième test

J'ai ensuite essayé :

``` sql
' ORDER BY 2-- -
```

La requête fonctionne également.

La deuxième colonne existe donc aussi.

### 3.3. Troisième test

J'ai poursuivi avec :

``` sql
' ORDER BY 3-- -
```

Cette fois, le serveur retourne une erreur.

Cela indique que la troisième colonne n'existe pas dans le résultat de
la requête initiale.

### Conclusion

Les résultats permettent de conclure que la requête initiale retourne
exactement **deux colonnes**.

  Payload      Résultat
  ------------ ------------
  ORDER BY 1   Fonctionne
  ORDER BY 2   Fonctionne
  ORDER BY 3   Erreur

Je connais maintenant le nombre de colonnes nécessaires pour construire
mes injections UNION.

------------------------------------------------------------------------

## 4. Identification des colonnes compatibles avec les données textuelles

Après avoir déterminé le nombre de colonnes, l'étape suivante consiste à
identifier les colonnes capables de recevoir des chaînes de caractères.

Cette vérification est importante, car les informations recherchées,
notamment les noms d'utilisateurs et les mots de passe, sont des données
textuelles.

J'ai donc effectué deux tests distincts en utilisant `UNION SELECT`.

### 4.1. Test de la première colonne

J'ai envoyé le payload suivant :

``` sql
' UNION SELECT 'aa',NULL-- -
```

La requête fonctionne et la valeur `aa` est acceptée.

Cela indique que la première colonne est compatible avec les données
textuelles.

### 4.2. Test de la deuxième colonne

J'ai ensuite testé la deuxième colonne avec le payload suivant :

``` sql
' UNION SELECT NULL,'aa'-- -
```

La requête fonctionne également.

La deuxième colonne accepte donc elle aussi les données textuelles.

### Conclusion

Les deux colonnes de la requête initiale sont compatibles avec les
chaînes de caractères.

  Colonne            Payload testé   Résultat
  ------------------ --------------- ------------
  Première colonne   'aa', NULL      Fonctionne
  Deuxième colonne   NULL, 'aa'      Fonctionne

Cette découverte est importante pour la suite de l'exploitation.

En effet, puisque les deux colonnes acceptent les données textuelles, je
pourrai récupérer simultanément les noms d'utilisateurs et leurs mots de
passe dans une seule requête UNION SELECT.

------------------------------------------------------------------------

## 5. Énumération des tables de la base de données

Après avoir identifié la structure de la requête initiale, je suis passé
à l'exploration de la base de données.

L'objectif est de découvrir les différentes tables présentes dans la
base afin d'identifier celle qui contient les informations
d'authentification.

Pour cela, j'ai interrogé :

``` sql
information_schema.tables
```

Cette table système contient des métadonnées sur les tables de la base
de données.

Elle possède notamment une colonne appelée `table_name`, qui permet de
récupérer le nom des différentes tables.

### Payload utilisé

``` sql
' UNION SELECT table_name,NULL FROM information_schema.tables-- -
```

### Explication

-   `UNION SELECT` permet de combiner la requête initiale avec une
    nouvelle requête.
-   `table_name` récupère le nom des tables.
-   `NULL` occupe la deuxième position.
-   `information_schema.tables` constitue la source des informations
    recherchées.
-   `-- -` permet de commenter la suite de la requête SQL initiale.

Après l'envoi de cette requête dans Burp Suite, plusieurs noms de tables
apparaissent dans la réponse de l'application.

En examinant les résultats, j'ai identifié une table particulièrement
intéressante :

``` text
users_feazqj
```

Cette table semble contenir les informations relatives aux comptes
utilisateurs.

Je vais maintenant examiner sa structure pour identifier les colonnes
qui contiennent les identifiants de connexion.

------------------------------------------------------------------------

## 6. Identification des colonnes de la table users_feazqj

Maintenant que le nom de la table est connu, il faut déterminer les noms
exacts de ses colonnes.

Pour cela, j'ai utilisé une autre table système :

``` sql
information_schema.columns
```

Elle contient des informations sur les colonnes des différentes tables
de la base de données.

La colonne `column_name` permet notamment de récupérer les noms des
colonnes.

### Payload utilisé

``` sql
' UNION SELECT column_name,NULL FROM information_schema.columns WHERE table_name='users_feazqj'-- -
```

### Explication

-   `column_name` permet de récupérer les noms des colonnes.
-   `information_schema.columns` contient les métadonnées relatives aux
    colonnes.
-   `WHERE table_name='users_feazqj'` permet de limiter les résultats
    aux colonnes de la table recherchée.

Après avoir envoyé cette requête, j'ai obtenu la liste des colonnes
présentes dans la table.

En examinant les résultats, j'ai identifié deux colonnes importantes :

``` text
username_kahixk
password_wzxozt
```

Ces deux colonnes correspondent respectivement aux noms d'utilisateurs
et aux mots de passe.

### Structure identifiée

  Table          Colonne           Rôle
  -------------- ----------------- -------------------
  users_feazqj   username_kahixk   Nom d'utilisateur
  users_feazqj   password_wzxozt   Mot de passe

La structure de la table contenant les informations d'authentification
est maintenant connue.

------------------------------------------------------------------------

## 7. Extraction des identifiants des utilisateurs

Après avoir identifié la table et ses colonnes, je peux maintenant
récupérer les informations d'authentification.

Les informations recherchées se trouvent dans :

**Table :**

``` text
users_feazqj
```

**Colonnes :**

``` text
username_kahixk
password_wzxozt
```

### 7.1. Extraction simultanée des usernames et passwords

Lors de l'étape précédente, j'ai confirmé que les deux colonnes de la
requête initiale acceptaient les données textuelles.

Il est donc possible d'utiliser les deux positions disponibles pour
récupérer simultanément les noms d'utilisateurs et leurs mots de passe.

Payload utilisé :

``` sql
' UNION SELECT username_kahixk,password_wzxozt FROM users_feazqj-- -
```

### Explication

-   `UNION SELECT` permet d'ajouter une nouvelle requête SQL à la
    requête initiale.
-   `username_kahixk` récupère les noms des utilisateurs.
-   `password_wzxozt` récupère les mots de passe correspondants.
-   `FROM users_feazqj` indique la table contenant les informations
    recherchées.
-   `-- -` permet de commenter la suite de la requête initiale.

La réponse de l'application affiche alors les deux informations dans
leurs colonnes respectives.

Cette fois, il n'est pas nécessaire d'effectuer deux requêtes distinctes
pour récupérer les usernames et les passwords.

Les deux informations sont obtenues simultanément grâce à la
compatibilité des deux colonnes avec les données textuelles.

------------------------------------------------------------------------

## 8. Identification du compte administrator

Après l'extraction des données, j'ai examiné les résultats afin de
retrouver le compte administrateur.

Le nom d'utilisateur recherché est :

``` text
administrator
```

J'ai ensuite récupéré le mot de passe correspondant à cet utilisateur
dans les résultats précédemment obtenus.

Je dispose maintenant des informations nécessaires pour effectuer une
connexion avec le compte administrateur.

------------------------------------------------------------------------

## 9. Connexion et validation du laboratoire

Pour terminer l'exploitation, je suis retourné sur la page de connexion
de l'application.

J'ai renseigné les informations récupérées :

-   **Username :** administrator
-   **Password :** Mot de passe extrait de la base de données.

Après validation du formulaire, l'application m'a connecté avec le
compte administrateur.

Le laboratoire affiche alors le statut **Solved**.

L'objectif est donc atteint.

------------------------------------------------------------------------

## 10. Bilan technique

Ce laboratoire m'a permis de mettre en pratique plusieurs techniques
importantes en matière de SQL Injection.

  -----------------------------------------------------------------------
  Technique                           Utilité
  ----------------------------------- -----------------------------------
  Apostrophe (`'`)                    Tester le comportement du paramètre
                                      face à une injection SQL

  `ORDER BY`                          Déterminer le nombre de colonnes

  `UNION SELECT`                      Combiner plusieurs requêtes SQL

  `NULL`                              Occuper une position dans le
                                      résultat

  `information_schema.tables`         Énumérer les tables de la base de
                                      données

  `information_schema.columns`        Découvrir les colonnes d'une table

  `WHERE`                             Filtrer les métadonnées recherchées

  `table_name`                        Récupérer les noms des tables

  `column_name`                       Récupérer les noms des colonnes
  -----------------------------------------------------------------------

### Les étapes essentielles à retenir

Une attaque UNION-based SQL Injection nécessite une démarche progressive
:

1.  Identifier le paramètre vulnérable.
2.  Déterminer le nombre de colonnes avec `ORDER BY`.
3.  Identifier les colonnes compatibles avec les données textuelles.
4.  Interroger `information_schema.tables` pour découvrir les tables.
5.  Interroger `information_schema.columns` pour découvrir les colonnes.
6.  Extraire simultanément les usernames et les passwords.
7.  Identifier le compte administrateur.
8.  Utiliser les identifiants récupérés pour se connecter.

### Mesures de protection

Pour éviter ce type de vulnérabilité, les développeurs doivent notamment
:

-   Utiliser des requêtes SQL paramétrées (Prepared Statements).
-   Éviter la concaténation directe des entrées utilisateur dans les
    requêtes SQL.
-   Appliquer le principe du moindre privilège aux comptes de base de
    données.
-   Limiter l'exposition des erreurs SQL aux utilisateurs.
-   Contrôler et valider les entrées reçues par l'application.

------------------------------------------------------------------------

## Conclusion

Ce laboratoire m'a permis de comprendre comment une vulnérabilité SQL
Injection peut être exploitée pour découvrir progressivement la
structure d'une base de données et accéder à des informations sensibles.

J'ai notamment appris à utiliser `ORDER BY` pour déterminer le nombre de
colonnes, à vérifier leur compatibilité avec les données textuelles,
puis à interroger `information_schema` pour découvrir les tables et les
colonnes.

Enfin, grâce à une injection UNION, j'ai pu récupérer simultanément les
noms d'utilisateurs et leurs mots de passe, puis utiliser les
identifiants du compte `administrator` pour valider le laboratoire.

**Statut final : LAB SOLVED**

**Compétence travaillée :** Énumération de base de données et extraction
d'informations à travers une SQL Injection de type UNION.
