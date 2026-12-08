# Lab 1 — SQL Injection : afficher les produits non publiés

## 1. Notions abordées

- Injection SQL (SQLi).
- Manipulation d'une clause `WHERE`.
- Utilisation de l'opérateur logique `OR`.
- Contournement d'une condition de filtrage.
- Compréhension du rôle de la condition `released = 1`.

## 2. Étapes de résolution

**Étape 1 — Identifier le point d'injection**

Accéder à la page contenant le filtre de catégories de produits et sélectionner une catégorie.

La requête SQL exécutée par l'application est de la forme :

```sql
SELECT * FROM products
WHERE category = 'Gifts' AND released = 1
```

**Étape 2 — Comprendre la vulnérabilité**

La valeur de la catégorie est directement intégrée dans la requête SQL.

L'objectif est de modifier la condition `WHERE` afin de contourner le filtre qui limite l'affichage aux produits publiés.

**Étape 3 — Exploiter l'injection**

Dans le paramètre de catégorie, utiliser la charge utile suivante :

```sql
' OR 1=1--
```

La requête devient conceptuellement :

```sql
SELECT * FROM products
WHERE category = '' OR 1=1--' AND released = 1
```

La condition `1=1` est toujours vraie. Le commentaire `--` neutralise la suite de la requête.

**Étape 4 — Vérifier le résultat**

L'application affiche les produits correspondant à la condition injectée, y compris des produits non publiés.

## 3. Conclusion

Ce laboratoire montre comment une injection SQL utilisant `OR` permet de modifier la logique d'une requête et de contourner une restriction d'affichage.