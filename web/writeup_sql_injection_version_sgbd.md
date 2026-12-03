# Write-up -- SQL Injection : Identification du type et de la version du système de gestion de base de données (SGBD)

## 1. Informations sur le challenge

-   **Plateforme :** PortSwigger Web Security Academy
-   **Catégorie :** Web Security -- SQL Injection
-   **Type de vulnérabilité :** Injection SQL basée sur `UNION`
-   **Difficulté :** Practitioner
-   **Statut :** Résolu
-   **Lien du challenge :** [SQL injection attack, querying the database
    type and version on MySQL and
    Microsoft](https://portswigger.net/web-security/learning-paths/sql-injection/sql-injection-examining-the-database-in-sql-injection-attacks/sql-injection/examining-the-database/lab-querying-database-version-mysql-microsoft)

## 2. Objectif du challenge

L'objectif de ce laboratoire est d'exploiter une vulnérabilité
d'injection SQL présente dans le filtre de catégories des produits d'une
application web.

L'exploitation consiste à utiliser une attaque SQL `UNION` afin
d'injecter une requête supplémentaire dans la requête initiale et de
récupérer des informations provenant de la base de données.

Le but final est d'afficher la chaîne de caractères correspondant à la
version du système de gestion de base de données (SGBD) utilisé par
l'application.

## 3. Identification de la vulnérabilité

Le laboratoire présente une vulnérabilité au niveau du paramètre
`category`, utilisé pour filtrer les produits selon leur catégorie.

Pour exploiter cette vulnérabilité, nous avons utilisé **Burp Suite**
afin d'intercepter la requête HTTP envoyée par le navigateur lors de la
sélection d'une catégorie.

L'objectif était de modifier la valeur du paramètre `category` pour y
injecter des instructions SQL.

## 4. Étapes de résolution

### Étape 1 : Interception de la requête HTTP

Après avoir accédé au laboratoire, nous avons sélectionné une catégorie
de produits afin de générer une requête HTTP.

Nous avons ensuite utilisé Burp Suite pour intercepter cette requête et
identifier le paramètre vulnérable :

`category`

Ce paramètre constitue notre point d'injection.

### Étape 2 : Détermination du nombre de colonnes

Avant de récupérer des informations dans la base de données, il est
nécessaire de connaître le nombre de colonnes retournées par la requête
initiale.

Pour cela, nous avons utilisé l'opérateur SQL `UNION SELECT`, qui permet
de combiner les résultats de deux requêtes SQL.

**Payload utilisé :**

``` sql
'+UNION+SELECT+'abc','def'#
```

**Explication du payload :**

-   `'` : ferme la chaîne de caractères initialement ouverte dans la
    requête SQL.
-   `UNION SELECT` : permet de combiner les résultats de la requête
    initiale avec ceux de notre requête injectée.
-   `'abc','def'` : introduit deux valeurs textuelles afin de vérifier
    le nombre de colonnes et leur capacité à contenir des données de
    type texte.
-   `#` : permet de commenter le reste de la requête SQL dans MySQL.

Le résultat confirme que la requête retourne **deux colonnes**, et que
les deux peuvent contenir des données textuelles.

Cette information est indispensable pour construire correctement notre
prochaine injection.

### Étape 3 : Récupération de la version de la base de données

Une fois le nombre de colonnes identifié, nous avons remplacé les
valeurs de test par une variable système permettant de récupérer la
version du SGBD.

**Payload utilisé :**

``` sql
'+UNION+SELECT+@@version,+NULL#
```

**Explication du payload :**

-   `'` : ferme la chaîne de caractères initiale.
-   `UNION SELECT` : combine les résultats de la requête originale avec
    ceux de notre requête injectée.
-   `@@version` : variable système permettant d'obtenir la chaîne de
    version du serveur de base de données.
-   `NULL` : permet de remplir la deuxième colonne afin de respecter le
    nombre de colonnes attendu.
-   `#` : commente la suite de la requête SQL dans MySQL.

Après l'envoi de cette injection, l'application affiche la chaîne de
version du serveur de base de données dans les résultats retournés.

## 5. Résultat obtenu

L'injection SQL `UNION` a permis de récupérer la version du SGBD en
exploitant le paramètre vulnérable `category`.

Le laboratoire a ainsi été validé.

**Résultat : Challenge résolu.**

> Remarque : la capture d'écran fournie ne montre pas la valeur exacte
> de la chaîne de version récupérée. Elle n'est donc pas précisée dans
> ce write-up.

## 6. Notions et compétences acquises

Cette manipulation m'a permis de mieux comprendre :

-   Le fonctionnement d'une injection SQL dans un paramètre HTTP.
-   L'utilisation de Burp Suite pour intercepter et modifier une
    requête.
-   Le fonctionnement de l'opérateur `UNION SELECT`.
-   L'importance de déterminer le nombre de colonnes avant une injection
    `UNION`.
-   La vérification de la compatibilité des colonnes avec les données
    textuelles.
-   L'utilisation de `@@version` pour identifier la version du serveur
    de base de données.

## 7. Conclusion

Ce laboratoire m'a permis de mettre en pratique une technique
d'exploitation SQL Injection basée sur l'opérateur `UNION`.

J'ai compris qu'une exploitation réussie ne consiste pas simplement à
injecter une instruction SQL au hasard. Il faut d'abord analyser la
requête, identifier le paramètre vulnérable, déterminer le nombre de
colonnes retournées et vérifier les types de données acceptés.

Une fois ces informations obtenues, il devient possible de construire
une injection adaptée pour récupérer des informations sur
l'environnement de base de données.

Cette technique montre notamment pourquoi les applications web doivent
utiliser des requêtes préparées et une validation appropriée des entrées
utilisateur.
