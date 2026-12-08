# Lab 3 — SQL Injection UNION : déterminer le nombre de colonnes

## 1. Notions abordées

- Injection SQL basée sur `UNION`.
- Fonctionnement de l'opérateur `UNION SELECT`.
- Détermination du nombre de colonnes d'une requête.
- Utilisation de `NULL`.
- Utilisation de `ORDER BY`.
- Compatibilité des structures de requêtes SQL.

## 2. Étapes de résolution

**Étape 1 — Identifier le point d'injection**

Accéder au filtre de catégories de produits.

Le paramètre de catégorie est vulnérable à une injection SQL.

**Étape 2 — Comprendre le fonctionnement de UNION**

L'opérateur `UNION` permet de combiner les résultats de plusieurs requêtes `SELECT`.

Pour que cette opération fonctionne, les deux requêtes doivent retourner le même nombre de colonnes.

**Étape 3 — Déterminer le nombre de colonnes**

Deux techniques sont possibles.

**Méthode 1 : utiliser ORDER BY**

Tester progressivement :

```sql
' ORDER BY 1--
' ORDER BY 2--
' ORDER BY 3--
' ORDER BY 4--
```

Lorsque l'application retourne une erreur, cela indique que le numéro de colonne demandé n'existe pas.

**Méthode 2 : utiliser UNION SELECT NULL**

Tester progressivement :

```sql
' UNION SELECT NULL--
' UNION SELECT NULL,NULL--
' UNION SELECT NULL,NULL,NULL--
' UNION SELECT NULL,NULL,NULL,NULL--
```

Chaque tentative ajoute une colonne.

**Étape 4 — Identifier le nombre de colonnes**

La charge utile suivante fonctionne :

```sql
' UNION SELECT NULL,NULL,NULL--
```

Elle permet de déterminer que la requête initiale retourne **3 colonnes**.

**Étape 5 — Vérifier la réussite**

L'application doit afficher une ligne supplémentaire correspondant aux valeurs `NULL` injectées.

## 3. Conclusion

Ce laboratoire permet de comprendre comment déterminer la structure d'une requête SQL vulnérable avant de construire une attaque `UNION` plus complète.