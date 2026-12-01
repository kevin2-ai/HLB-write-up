# Write-up : OSINT, enquête « Byte Lotus »

**Catégorie :** OSINT
**Outils :** Holehe, Gravatar, Instagram, CyberChef / PowerShell / `base64`
**Flags :** 2 (un par partie)

---

# Partie 1 : retrouver « Lambo » via son e-mail

**Format du flag :** `***{******_*******_***_****_**********}`

## 1. Contexte

Une capture d'une conversation Discord montre deux personnages, **Ponzi - Influencer** et **Lambo!**, au resort *Byte Lotus*. Ponzi demande à Lambo son pseudo de réseau social. Lambo répond de façon évasive et laisse deux informations :

- Il utilisait un **outil gratuit** pour importer son profil et lier d'autres comptes, dont le nom **commence par un « G »**.
- Son meilleur moyen de contact est : `lambobytelotushotel@gmail.com`

## 2. Analyse

| Indice | Interprétation |
|---|---|
| Outil gratuit pour lier ses profils | Service de profil public lié à un e-mail |
| Nom commençant par « G » | **Gravatar** |
| Adresse e-mail fournie | Point de départ de la recherche |

Gravatar identifie chaque profil par le **hash MD5 de l'adresse e-mail** (en minuscules).

## 3. Résolution

### Étape 1 : Holehe

```bash
pip3 install holehe
holehe --only-used lambobytelotushotel@gmail.com
```

Holehe signale un compte **Gravatar** (`[+]`) et donne le lien du profil.

### Étape 2 : profil Gravatar

Le profil de **Lambo** (*Lam-boh · Byte Lotus Hotel*) contient le message « Funny thing about email hashes, they follow you places you didn't expect... » suivi de la chaîne :

```
VEhNe1MzY3JlVF9QcjBmaWwzX0g0c19iMzNuX0lkZW50MWZpM2R9
```

### Étape 3 : décodage Base64

```bash
echo "VEhNe1MzY3JlVF9QcjBmaWwzX0g0c19iMzNuX0lkZW50MWZpM2R9" | base64 -d
```

Avec CyberChef : recette **From Base64**.

### Méthode alternative (sans Holehe)

```bash
echo -n "lambobytelotushotel@gmail.com" | md5sum
```

Puis ouvrir `https://gravatar.com/<hash_md5>`.

## 4. Flag de la partie 1

```
THM{S3creT_Pr0fil3_H4s_b33n_Ident1fi3d}
```

---

# Partie 2 : la brochure et le compte de Vera

## 1. Contexte

Le challenge fournit une brochure, `thebrochure.png` (726 x 934 px, RGBA), pour **Byte Lotus Resorts**.

## 2. Analyse des métadonnées

```powershell
& "$env:APPDATA\Python\Python312\Scripts\hachoir-metadata.exe" "C:\Users\brave\Downloads\thebrochure.png"
```

Résultat : uniquement des informations techniques (dimensions, format RGBA, compression deflate, 3779 DPI). Aucun indice utile dans les métadonnées : les indices sont **dans l'image**.

## 3. Indices visibles sur la brochure

| Élément | Ce que ça suggère |
|---|---|
| « A polished first impression can still leave a **trail** » | Suivre une trace laissée en ligne |
| Date : **MON JUL 27** | Repère temporel pour filtrer des publications |
| « Some things aren't posted. Some clues are. Find us on **Instagram** or not. » | Un compte Instagram du resort contient des indices |
| Concierge **VERA** | Un personnage dont il faut retrouver le compte |
| « Luxury. Signals. Secrets. » | Des signaux et traces à relever |

## 4. Résolution

1. Recherche du compte Instagram du resort *Byte Lotus*.
2. Recherche du compte lié au personnage **Vera**.
3. Relevé de **trois chaînes Base64** : *(à compléter : où elles ont été trouvées, par exemple bio, légende, publication ou story)*.

| Morceau | Décodé |
|---|---|
| `VEhNe1YzckBzX2FD` | `THM{V3r@s_aC` |
| `QzB1bnRfaDRzX2Iz` | `C0unt_h4s_b3` |
| `M25fZjB1bmQhfQ==` | `3n_f0und!}` |

Décodage dans PowerShell :

```powershell
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String("VEhNe1YzckBzX2FD"))
```

Les trois morceaux sont concaténés dans l'ordre pour former le flag. En leet speak : « Vera's account has been found ».

## 5. Flag de la partie 2

```
THM{V3r@s_aCC0unt_h4s_b33n_f0und!}
```

---

# Enseignements

- Une adresse e-mail est un **identifiant pivot** : elle relie plusieurs comptes entre eux.
- Les hashs d'e-mail de Gravatar rendent un profil retrouvable par toute personne qui connaît l'adresse.
- Une absence de métadonnées exploitables n'est pas un échec : les indices peuvent être **visibles** dans le contenu (texte mis en couleur, slogans, noms).
- Un flag peut être **découpé en plusieurs morceaux encodés** : toujours tout décoder, puis assembler dans l'ordre.
- **Bonne pratique :** utiliser des adresses distinctes selon les services et supprimer les profils inutilisés.

> Holehe et ce type de recherche doivent être utilisés uniquement dans un cadre légal : CTF, ses propres adresses, ou audit autorisé.