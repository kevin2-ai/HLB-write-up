# Write-up : OSINT, retrouver « Lambo » via son e-mail

**Catégorie :** OSINT
**Outils :** Holehe, Gravatar, CyberChef / `base64`
**Format du flag :** `***{******_*******_***_****_**********}`

---

## 1. Contexte

Le challenge fournit une capture d'une conversation Discord entre deux personnages, **Ponzi - Influencer** et **Lambo!**, qui séjournent au resort *Byte Lotus*.

Ponzi demande à Lambo son pseudo de réseau social. Lambo répond de façon évasive et laisse deux informations :

- Il utilisait un **outil gratuit** permettant d'importer son profil et de lier d'autres comptes, dont le nom **commence par un « G »**.
- Son meilleur moyen de contact est une adresse e-mail : `lambobytelotushotel@gmail.com`

L'objectif est de retrouver le profil caché derrière cette adresse.

---

## 2. Analyse

| Indice | Interprétation |
|---|---|
| Outil gratuit pour importer son profil et lier d'autres comptes | Service de profil public lié à un e-mail |
| Nom commençant par « G » | **Gravatar** |
| Adresse e-mail fournie | Point de départ de la recherche |

Gravatar identifie chaque profil par le **hash MD5 de l'adresse e-mail** (en minuscules). Une adresse permet donc de retrouver directement la page associée.

---

## 3. Résolution

### Étape 1 : vérifier l'e-mail avec Holehe

```bash
pip3 install holehe
holehe --only-used lambobytelotushotel@gmail.com
```

Holehe teste l'existence d'un compte sur de nombreux sites à partir de l'adresse. Le résultat signale un compte **Gravatar** (`[+]`) et donne le lien du profil.

### Étape 2 : ouvrir le profil Gravatar

Le profil de **Lambo** (*Lam-boh · Byte Lotus Hotel*) affiche ce message :

> Funny thing about email hashes, they follow you places you didn't expect. Glad you found the right corner of the internet! Here is your prize:

suivi de la chaîne :

```
VEhNe1MzY3JlVF9QcjBmaWwzX0g0c19iMzNuX0lkZW50MWZpM2R9
```

### Étape 3 : décoder la chaîne

La chaîne est du **Base64** (caractères alphanumériques, longueur multiple de 4).

```bash
echo "VEhNe1MzY3JlVF9QcjBmaWwzX0g0c19iMzNuX0lkZW50MWZpM2R9" | base64 -d
```

Avec CyberChef : recette **From Base64**.

Résultat :

```
THM{S3creT_Pr0fil3_H4s_b33n_Ident1fi3d}
```

Le flag respecte le format attendu : `***{******_*******_***_****_**********}` (6 / 7 / 3 / 4 / 10 caractères).

---

## 4. Méthode alternative (sans Holehe)

Gravatar étant basé sur le hash MD5 de l'e-mail :

```bash
echo -n "lambobytelotushotel@gmail.com" | md5sum
```

Puis ouvrir `https://gravatar.com/<hash_md5>` dans le navigateur.

---

## 5. Flag

```
THM{S3creT_Pr0fil3_H4s_b33n_Ident1fi3d}
```

---

## 6. Enseignements

- Une adresse e-mail est un **identifiant pivot** : elle relie plusieurs comptes entre eux.
- Les hashs d'e-mail utilisés par Gravatar rendent un profil retrouvable par n'importe qui connaissant l'adresse.
- Un indice vague dans une conversation (« un outil qui commence par un G ») peut suffire à orienter une recherche OSINT.
- **Bonne pratique :** utiliser des adresses distinctes selon les services, et supprimer les profils inutilisés au lieu de simplement cesser de les utiliser.

> Holehe et ce type de recherche doivent être utilisés uniquement dans un cadre légal : CTF, ses propres adresses, ou audit autorisé.