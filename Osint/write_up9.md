# TryHackMe – ACME Jet Solutions

## Objectif du challenge

L'objectif de ce challenge OSINT était d'analyser les informations publiques et les métadonnées d'un document interne divulgué accidentellement par un développeur d'ACME Jet Solutions, afin d'identifier la personne responsable de la maintenance des systèmes et de retrouver le flag final.

## 1. Analyse du document

Le document fourni était un fichier au format ODT nommé :

`internal-docs-1769695301727.odt`

Son contenu mentionnait plusieurs améliorations apportées au système interne de l'entreprise :

- Optimisation des requêtes de base de données.
- Amélioration de la journalisation de l'authentification des utilisateurs.
- Correction de bugs mineurs.
- Autres améliorations techniques.

Le document comportait également deux informations importantes :

- **From :** Mark
- **To :** Robin

## 2. Extraction des métadonnées

Un fichier ODT étant une archive ZIP contenant plusieurs fichiers XML, j'ai utilisé Python et le module `zipfile` pour examiner sa structure.

Commande utilisée :

```python
import zipfile

fichier = "internal-docs-1769695301727.odt"

with zipfile.ZipFile(fichier) as archive:
    print(archive.namelist())
```

J'ai ensuite extrait le contenu des fichiers XML, notamment `meta.xml`.

Les métadonnées ont révélé les informations suivantes :

| Propriété | Valeur |
|---|---|
| Date de création | 29 janvier 2026 |
| Dernière modification | 29 janvier 2026 |
| Logiciel utilisé | LibreOffice 25.8.4.2 |
| Système | Linux x86_64 |
| Nombre de modifications | 4 |
| Durée d'édition | 29 min 54 s |
| Langue | Anglais (États-Unis) |
| Nom d'utilisateur interne | `markwilliams7243` |

L'indice le plus important était le champ personnalisé **Internal username**, contenant `markwilliams7243`.

## 3. Recherche OSINT

À partir de cet identifiant, j'ai effectué une recherche sur YouTube.

J'ai retrouvé un compte utilisant le pseudo :

`@markwilliams7243`

L'auteur de ce compte affichait le flag final dans son contenu.

Cette découverte a permis de relier l'identifiant présent dans les métadonnées du document au compte YouTube de son auteur.

## 4. Flag final

```text
THM{Y0u_f0und_7h3_fin4l_fl4g!}
```

## 5. Conclusion

Ce challenge montre l'importance de l'analyse des métadonnées dans une investigation OSINT.

Même lorsqu'un document ne contient aucune information sensible dans son texte visible, ses métadonnées peuvent révéler des identifiants, des dates, des logiciels utilisés et d'autres éléments permettant de retrouver l'auteur.

**Outils utilisés :**
- Python
- Module `zipfile`
- Analyse XML
- Recherche OSINT
- YouTube

