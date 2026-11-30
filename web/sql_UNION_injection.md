# SQL Injection --- Attaque UNION

## 1. Objectif de la séance

Cette séance présente la méthode permettant d'exploiter une injection
SQL de type **UNION** dans un filtre de catégories de produits, afin de
récupérer des informations provenant d'une autre table de la base de
données.

Les manipulations décrites ici correspondent aux laboratoires
PortSwigger Web Security Academy suivants :

1.  Déterminer le nombre de colonnes retournées par la requête.
2.  Trouver une colonne compatible avec les données textuelles.
3.  Récupérer des données provenant d'une autre table.
4.  Récupérer plusieurs valeurs dans une seule colonne grâce à la
    concaténation.

Dans les laboratoires présentés, l'injection a été réalisée directement
dans la barre d'adresse du navigateur. **Burp Suite n'a donc pas été
utilisé pour intercepter les requêtes.**

> **Cadre d'utilisation :** les exemples sont à reproduire uniquement
> dans les laboratoires prévus à cet effet ou sur une application pour
> laquelle on possède une autorisation explicite de test.

------------------------------------------------------------------------

## 2. Comprendre le principe de l'attaque UNION

Une application web peut envoyer une requête SQL à la base de données
pour récupérer les produits d'une catégorie. Une requête simplifiée
pourrait ressembler à ceci :

``` sql
SELECT name, description
FROM products
WHERE category = 'Gifts';
```

Si le paramètre `category` est vulnérable et que l'application réinjecte
directement sa valeur dans la requête SQL sans traitement adapté, il
peut être possible de modifier la requête.

L'opérateur SQL `UNION` permet de combiner les résultats de deux
requêtes `SELECT` :

``` sql
SELECT colonne1, colonne2 FROM table1
UNION
SELECT colonne1, colonne2 FROM table2;
```

Pour que cette combinaison fonctionne, les deux requêtes doivent
notamment :

-   retourner le même nombre de colonnes ;
-   retourner, dans chaque position, des types de données compatibles.

L'objectif est donc de découvrir la structure de la requête initiale
avant de chercher à récupérer les informations intéressantes.

### Pourquoi utiliser UNION ?

Dans le contexte du laboratoire, les résultats de la requête SQL sont
affichés dans la réponse de l'application. Si une injection UNION est
possible, les données ajoutées par la seconde requête peuvent donc
apparaître sur la page.

------------------------------------------------------------------------

## 3. Choisir entre l'URL et Burp Suite

Il existe plusieurs façons de transmettre des paramètres à une
application web. Le choix de la méthode dépend de la manière dont la
requête est construite.

### 3.1. Quand peut-on injecter directement dans l'URL ?

On peut privilégier la barre d'adresse lorsque :

-   le paramètre testé est transmis avec la méthode HTTP **GET** ;
-   le paramètre apparaît dans l'URL, sous la forme `?paramètre=valeur`
    ;
-   on peut modifier directement cette valeur dans la barre d'adresse ;
-   aucune information indispensable au test ne dépend d'un corps de
    requête ou d'un en-tête particulier.

Exemple d'URL :

``` text
https://exemple.test/products?category=Gifts
```

Ici, `category` est visible dans l'URL. Dans un laboratoire autorisé, on
peut remplacer la valeur `Gifts` par une valeur de test contenant le
payload SQL.

**Point important :** ce n'est pas simplement le fait qu'un site affiche
ou non ses paramètres qui détermine la vulnérabilité. C'est surtout la
méthode HTTP et l'emplacement du paramètre dans la requête. Un paramètre
GET est généralement visible dans l'URL ; un paramètre POST se trouve
généralement dans le corps de la requête.

### 3.2. Quand faut-il utiliser Burp Suite ?

Burp Suite est particulièrement utile lorsque :

-   le formulaire envoie les données avec la méthode **POST** ;
-   le paramètre à tester se trouve dans le corps de la requête et non
    dans l'URL ;
-   la requête contient des cookies, des en-têtes ou des jetons
    nécessaires ;
-   l'application utilise une requête complexe qu'il serait difficile de
    reconstruire manuellement ;
-   on souhaite modifier précisément un paramètre, répéter les tests et
    comparer les réponses.

Exemple simplifié d'une requête POST :

``` http
POST /products/filter HTTP/1.1
Host: exemple.test
Content-Type: application/x-www-form-urlencoded

category=Gifts
```

Dans ce cas, la valeur `category` se trouve après la ligne vide, dans le
corps de la requête. Modifier uniquement la barre d'adresse ne permet
pas de modifier ce paramètre. On peut utiliser Burp Suite pour
intercepter la requête, envoyer celle-ci dans Repeater, puis modifier le
paramètre testé.

### 3.3. Tableau récapitulatif

  -----------------------------------------------------------------------
  Situation                           Méthode conseillée
  ----------------------------------- -----------------------------------
  Paramètre GET visible et modifiable Barre d'adresse
  dans l'URL                          

  Paramètre transmis dans le corps    Burp Suite
  d'une requête POST                  

  Requête nécessitant des cookies ou  Burp Suite
  des en-têtes particuliers           

  Requête complexe à rejouer et à     Burp Suite
  comparer                            
  -----------------------------------------------------------------------

**À retenir :** GET ne signifie pas automatiquement qu'une injection SQL
existe. Cela signifie seulement que le paramètre est accessible dans
l'URL. La vulnérabilité doit être vérifiée par des tests.

------------------------------------------------------------------------

## 4. Étape 1 --- Déterminer le nombre de colonnes

Avant d'utiliser UNION pour récupérer des données, il faut connaître le
nombre de colonnes retournées par la requête initiale.

Dans le laboratoire, le point d'entrée est le filtre de catégorie de
produits. On commence par ouvrir une catégorie normale, puis on modifie
la valeur du paramètre dans l'URL.

### 4.1. Première méthode : utiliser ORDER BY

On peut tester successivement :

``` sql
' ORDER BY 1--
```

Puis :

``` sql
' ORDER BY 2--
```

Puis :

``` sql
' ORDER BY 3--
```

Et ainsi de suite si nécessaire.

`ORDER BY n` demande à la base de données de trier le résultat selon la
colonne numéro `n`.

-   Si la requête fonctionne, cette position existe.
-   Si une erreur apparaît, la position demandée dépasse probablement le
    nombre de colonnes disponibles.

Par exemple, si `ORDER BY 1` et `ORDER BY 2` fonctionnent, mais que
`ORDER BY 3` provoque une erreur, la requête retourne probablement
**deux colonnes**.

### 4.2. Deuxième méthode : utiliser UNION SELECT avec NULL

On peut également tester le nombre de colonnes en ajoutant des valeurs
`NULL`.

Premier test :

``` sql
' UNION SELECT NULL--
```

Deuxième test :

``` sql
' UNION SELECT NULL,NULL--
```

Troisième test :

``` sql
' UNION SELECT NULL,NULL,NULL--
```

On ajoute une valeur `NULL` à chaque nouvel essai.

Le but est d'obtenir une requête UNION qui ne provoque plus d'erreur
liée au nombre de colonnes.

Dans notre cas, le payload à deux colonnes est :

``` sql
' UNION SELECT NULL,NULL--
```

Cela indique que la requête initiale retourne **deux colonnes**.

### 4.3. Pourquoi commencer avec NULL ?

`NULL` permet de tester la structure de la requête sans imposer
immédiatement une valeur textuelle ou numérique à chaque colonne.

Cette étape sert uniquement à déterminer le nombre de colonnes. Elle ne
permet pas encore de savoir quelle colonne peut afficher du texte.

------------------------------------------------------------------------

## 5. Étape 2 --- Trouver une colonne compatible avec les données textuelles

Une fois le nombre de colonnes déterminé, il faut identifier celles qui
peuvent recevoir une chaîne de caractères.

Cette étape est nécessaire parce que les informations recherchées ---
par exemple les noms d'utilisateur et les mots de passe --- sont
généralement stockées sous forme de texte.

Dans notre cas, nous avons identifié deux colonnes. Il faut donc tester
les positions une par une.

### 5.1. Tester la première colonne

On place une chaîne de caractères dans la première colonne et `NULL`
dans la deuxième :

``` sql
' UNION SELECT 'a',NULL--
```

Si la requête fonctionne et que la valeur `a` apparaît dans la réponse,
la première colonne accepte les données textuelles.

### 5.2. Tester la deuxième colonne

On place maintenant `NULL` dans la première colonne et une chaîne de
caractères dans la deuxième :

``` sql
' UNION SELECT NULL,'a'--
```

Si la requête fonctionne et que la valeur `a` apparaît dans la réponse,
la deuxième colonne accepte également les données textuelles.

### 5.3. Interpréter les résultats

Il faut distinguer deux choses :

-   **La requête fonctionne :** les types de données sont compatibles
    avec les positions testées.
-   **La valeur apparaît dans la page :** la colonne est non seulement
    compatible, mais son contenu est également rendu dans la réponse
    visible.

Une colonne peut être compatible avec le texte sans que son contenu soit
affiché de manière évidente dans la page. Il faut donc observer la
réponse, et pas seulement l'absence d'erreur.

Dans la suite de ce write-up, le payload final demandé place `NULL` en
première position et la donnée textuelle concaténée en deuxième
position. Cela suppose donc que **la deuxième colonne accepte les
données textuelles** et que son contenu peut être observé dans la
réponse.

> Si les tests du laboratoire montrent au contraire que seule la
> première colonne accepte le texte, il faut inverser les positions dans
> les payloads suivants : mettre la donnée textuelle en première
> position et `NULL` en deuxième position. Il ne faut pas conserver un
> payload dont la position textuelle est incompatible avec le résultat
> des tests.

------------------------------------------------------------------------

## 6. Étape 3 --- Récupérer des données provenant d'une autre table

Après avoir identifié le nombre de colonnes et une colonne compatible
avec le texte, on peut chercher à récupérer des données provenant d'une
autre table.

L'énoncé du laboratoire indique que la base de données contient une
table appelée `users`, avec deux colonnes :

-   `username` : le nom d'utilisateur ;
-   `password` : le mot de passe.

La requête doit donc sélectionner ces deux informations dans la table
`users`.

### 6.1. Pourquoi ne pas sélectionner directement les deux colonnes ?

La requête initiale retourne deux colonnes, mais il faut tenir compte de
la compatibilité des types et de l'affichage.

Le laboratoire suivant porte précisément sur la récupération de
plusieurs valeurs dans une seule colonne. Pour cela, on va réunir
`username` et `password` dans une seule expression textuelle.

------------------------------------------------------------------------

## 7. Étape 4 --- Concaténer plusieurs valeurs dans une seule colonne

La concaténation consiste à joindre plusieurs chaînes de caractères pour
produire une seule chaîne.

Dans ce laboratoire, on souhaite afficher le nom d'utilisateur et le mot
de passe dans une même colonne, en les séparant par un caractère
facilement identifiable.

### 7.1. Utiliser l'opérateur `||`

Dans le SGBD utilisé par le laboratoire, l'opérateur `||` permet de
concaténer des chaînes de caractères.

La forme générale est :

``` sql
valeur1 || 'séparateur' || valeur2
```

Dans notre cas :

``` sql
username || '~' || password
```

Le caractère `~` sert de séparateur. Il permet de distinguer
visuellement le nom d'utilisateur du mot de passe dans le résultat.

Par exemple, si la base contient :

  username        password
  --------------- ------------
  administrator   exemple123

Le résultat de la concaténation sera :

``` text
administrator~exemple123
```

### 7.2. Pourquoi utiliser NULL dans la première colonne ?

La requête UNION doit toujours retourner deux colonnes, puisque la
requête initiale en retourne deux.

Nous utilisons donc :

-   `NULL` pour la première colonne ;
-   l'expression concaténée pour la deuxième colonne.

Le payload est :

``` sql
' UNION SELECT NULL, username || '~' || password FROM users--
```

C'est la forme à saisir dans la valeur du paramètre vulnérable,
directement dans la barre de recherche ou dans l'URL du laboratoire,
selon le fonctionnement de la page.

**Attention aux guillemets :** les guillemets simples autour de `~`
indiquent que le séparateur est une chaîne de caractères. Les guillemets
qui ferment la valeur initiale du paramètre et ceux qui entourent le
séparateur ont des rôles différents.

### 7.3. Pourquoi ne pas utiliser `+` ?

Dans cette séance, nous utilisons directement `||` pour la
concaténation.

Il ne faut pas remplacer automatiquement cet opérateur par `+` : le
comportement dépend du système de gestion de base de données. Dans le
contexte de ce laboratoire, la syntaxe étudiée est :

``` sql
username || '~' || password
```

### 7.4. Comprendre chaque partie du payload final

``` sql
' UNION SELECT NULL, username || '~' || password FROM users--
```

  -----------------------------------------------------------------------
  Partie                              Rôle
  ----------------------------------- -----------------------------------
  `'`                                 Ferme la chaîne commencée dans la
                                      requête initiale

  `UNION SELECT`                      Ajoute les résultats d'une deuxième
                                      requête

  `NULL`                              Fournit la première colonne
                                      attendue

  `username`                          Récupère le nom d'utilisateur

  `||`                                Concatène les valeurs

  `'~'`                               Insère un séparateur entre les deux
                                      valeurs

  `password`                          Récupère le mot de passe

  `FROM users`                        Indique la table source des
                                      informations

  `--`                                Commente la fin de la requête
                                      initiale dans le contexte du
                                      laboratoire
  -----------------------------------------------------------------------

Le commentaire `--` empêche la fin de la requête initiale de perturber
l'injection. Selon le SGBD, un espace après les deux tirets peut être
nécessaire. Dans une URL, les espaces peuvent être encodés.

### 7.5. Résultat attendu

La réponse de l'application doit contenir des lignes dans lesquelles les
valeurs sont réunies :

``` text
utilisateur1~motdepasse1
utilisateur2~motdepasse2
administrator~motdepasse_administrateur
```

Les valeurs ci-dessus sont uniquement des exemples de présentation. Les
vraies valeurs sont celles renvoyées par le laboratoire.

On repère ensuite la ligne correspondant à l'utilisateur
`administrator`.

------------------------------------------------------------------------

## 8. Étape 5 --- Se connecter avec le compte administrator

L'objectif final du laboratoire est de se connecter à l'application avec
le compte `administrator`.

À partir du résultat affiché :

1.  Repérer la ligne dont le nom d'utilisateur est `administrator`.
2.  Lire la valeur située après le séparateur `~` : il s'agit du mot de
    passe associé.
3.  Revenir à la page de connexion du laboratoire.
4.  Saisir `administrator` comme nom d'utilisateur.
5.  Saisir le mot de passe récupéré dans le champ correspondant.
6.  Valider le formulaire.

Si les identifiants sont corrects, l'application authentifie
l'utilisateur `administrator` et le laboratoire est résolu.

------------------------------------------------------------------------

## 9. Récapitulatif de la démarche complète

Voici l'ordre logique à respecter pour une attaque UNION de ce type :

  -----------------------------------------------------------------------------------------------------------------
  Étape                   Objectif                Exemple de payload
  ----------------------- ----------------------- -----------------------------------------------------------------
  1                       Tester le nombre de     `' ORDER BY 1--`
                          colonnes avec ORDER BY  

  2                       Confirmer le nombre de  `' UNION SELECT NULL,NULL--`
                          colonnes avec NULL      

  3                       Tester la première      `' UNION SELECT 'a',NULL--`
                          colonne avec du texte   

  4                       Tester la deuxième      `' UNION SELECT NULL,'a'--`
                          colonne avec du texte   

  5                       Récupérer les deux      `' UNION SELECT NULL, username || '~' || password FROM users--`
                          champs en une seule     
                          colonne                 

  6                       Utiliser les            Connexion sur la page du laboratoire
                          identifiants du compte  
                          administrator           
  -----------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 10. Points importants à retenir

-   Une attaque UNION nécessite que les deux requêtes SELECT retournent
    le même nombre de colonnes.
-   Les types de données des colonnes correspondantes doivent être
    compatibles.
-   `NULL` est utile pour déterminer le nombre de colonnes sans devoir
    connaître immédiatement leurs types.
-   Une chaîne de test comme `'a'` permet de vérifier si une colonne
    accepte du texte.
-   Il faut observer la réponse de l'application pour identifier la
    colonne dont le contenu est visible.
-   `||` permet de concaténer plusieurs chaînes dans le laboratoire
    étudié.
-   Le séparateur `~` permet de distinguer les valeurs concaténées.
-   L'URL est pratique lorsque le paramètre GET est directement
    accessible dans la barre d'adresse.
-   Burp Suite est préférable lorsque le paramètre se trouve dans le
    corps d'une requête POST ou lorsque la requête nécessite des
    cookies, des en-têtes ou des modifications plus précises.
-   Une erreur peut venir du nombre de colonnes, d'un type incompatible,
    d'une chaîne mal fermée ou d'un commentaire SQL mal placé. Il faut
    isoler ces causes au lieu de modifier plusieurs éléments à la fois.

## Conclusion

Cette séance a permis de comprendre la progression d'une attaque SQL
Injection UNION : commencer par déterminer le nombre de colonnes,
identifier celles qui acceptent les données textuelles, puis récupérer
des informations provenant d'une autre table.

La concaténation avec `||` est particulièrement utile lorsque plusieurs
informations doivent être récupérées alors qu'une seule colonne de la
réponse peut afficher du texte. Dans le laboratoire étudié, elle permet
de réunir `username` et `password` dans une même sortie, séparés par le
caractère `~`, puis d'utiliser les identifiants du compte
`administrator` pour terminer le défi.
