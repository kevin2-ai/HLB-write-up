# Write-up : OSINT, la brochure Byte Lotus et le compte de Vera

**Catégorie :** OSINT
**Outils :** Hachoir, Instagram, CyberChef / PowerShell
**Fichier fourni :** `thebrochure.png` (726 x 934 px, RGBA)

---

## 1. Contexte

Le challenge fournit une brochure publicitaire pour **Byte Lotus Resorts**. Il faut en tirer les indices qui mènent au compte d'un personnage du resort.

---

## 2. Analyse des métadonnées

```powershell
& "$env:APPDATA\Python\Python312\Scripts\hachoir-metadata.exe" "C:\Users\brave\Downloads\thebrochure.png"
```

Résultat : uniquement des informations techniques (dimensions, format RGBA, compression deflate, 3779 DPI). Aucun indice exploitable.

**Conclusion :** les indices sont **dans l'image**, pas dans les métadonnées.

---

## 3. Indices visibles sur la brochure

| Élément | Ce que ça suggère |
|---|---|
| « A polished first impression can still leave a **trail** » | Suivre une trace laissée en ligne |
| Date : **MON JUL 27** | Repère temporel pour filtrer des publications |
| « Some things aren't posted. Some clues are. Find us on **Instagram** or not. » | Un compte Instagram contient des indices |
| Concierge **VERA** | Personnage dont il faut retrouver le compte |
| « Luxury. Signals. Secrets. » | Des signaux et traces à relever |

Les mots **trail**, **Instagram** et **VERA** sont mis en orange : ce sont les pistes principales.

---

## 4. Résolution

1. Recherche du compte Instagram de *Byte Lotus*.
2. Recherche du compte lié à **Vera**.
3. Relevé de **trois chaînes Base64** sur ce compte.

| Morceau | Décodé |
|---|---|
| `VEhNe1YzckBzX2FD` | `THM{V3r@s_aC` |
| `QzB1bnRfaDRzX2Iz` | `C0unt_h4s_b3` |
| `M25fZjB1bmQhfQ==` | `3n_f0und!}` |

Décodage dans PowerShell :

```powershell
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String("VEhNe1YzckBzX2FD"))
```

Ou avec CyberChef : recette **From Base64**.

Les trois morceaux sont concaténés dans l'ordre pour former le flag. En leet speak, il se lit : « Vera's account has been found ».

---

## 5. Flag

```
THM{V3r@s_aCC0unt_h4s_b33n_f0und!}
```

---

## 6. Enseignements

- Une absence de métadonnées exploitables n'est pas un échec : les indices peuvent être **visibles** dans le contenu (texte mis en couleur, slogans, noms).
- Un flag peut être **découpé en plusieurs morceaux encodés** : tout décoder, puis assembler dans l'ordre.
- Une brochure ou un support de communication peut servir de **point d'entrée** vers des comptes sur les réseaux sociaux.

> Ce type de recherche doit être utilisé uniquement dans un cadre légal : CTF, ses propres comptes, ou audit autorisé.