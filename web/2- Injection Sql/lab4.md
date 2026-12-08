# Lab 4 — SQL Injection UNION : identifier une colonne compatible avec les chaînes

## 1. Notions abordées

- Injection SQL avec `UNION SELECT`.
- Compatibilité des types de données SQL.
- Identification des colonnes acceptant des chaînes de caractères.
- Utilisation de valeurs de test.
- Validation d'une injection à partir de la réponse de l'application.

## 2. Étapes de résolution

**Étape 1 — Identifier le point d'injection**

Accéder au filtre de catégories de produits.

Le paramètre de catégorie permet d'injecter une requête SQL.

**Étape 2 — Déterminer le nombre de colonnes**

À partir du laboratoire précédent, on sait que la requête initiale retourne trois colonnes.

La structure de l'injection doit donc également contenir trois valeurs.

**Étape 3 — Comprendre la compatibilité des types**

Avec `UNION SELECT`, les colonnes des deux requêtes doivent être compatibles en termes de types de données.

L'objectif est d'identifier laquelle des trois colonnes accepte une valeur de type chaîne de caractères.

**Étape 4 — Tester une valeur aléatoire**

Le laboratoire fournit une chaîne aléatoire à afficher dans les résultats.

Dans ce laboratoire, la valeur fournie est :

```text
aZqYNK
```

Utiliser la charge utile suivante :

```sql
' UNION SELECT NULL,'aZqYNK',NULL--
```

La chaîne est placée dans la deuxième colonne, tandis que les autres colonnes reçoivent `NULL`.

**Étape 5 — Vérifier le résultat**

Soumettre la charge utile dans le paramètre de catégorie.

Si la chaîne `aZqYNK` apparaît dans les résultats, cela confirme que la deuxième colonne est compatible avec les données de type chaîne.

## 3. Conclusion

Ce laboratoire montre comment utiliser `UNION SELECT` pour identifier les colonnes capables de recevoir des chaînes de caractères. Cette technique est une étape préparatoire à l'extraction de données provenant d'autres tables.