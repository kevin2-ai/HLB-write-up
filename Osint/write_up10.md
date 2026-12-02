# Write-up OSINT : « You’ve Been Pwned! » (Sakura Room)

*Décembre 2026 · Catégorie : OSINT · Outils : PowerShell, git, gpg, holehe, Etherscan*

## Résumé

| Question | Réponse | Où elle se trouve |
|---|---|---|
| Message caché dans le binaire | *A picture is worth 1000 words but metadata is worth more* | Arrière-plan de l’image |
| Pseudo du créateur | `SakuraSnowAngelAiko` | Métadonnées du SVG |
| E-mail de l’attaquant | `SakuraSnowAngel83@protonmail.com` | Clé PGP du dépôt `PGP` |
| Portefeuille Ethereum | `0xa102397dbeeBeFD8cD2F73A89122fCdB53abB6ef` | Historique Git du dépôt `ETH` |
| Pool de minage (23/01/2021 UTC) | Ethermine | Cohérent avec le script ; confirmé par des write-ups publics |
| Autre cryptomonnaie échangée | Tether (USDT) | Confirmé par des write-ups publics |

## 1. Point de départ : l’image

L’énoncé fournit une image rose « You’ve Been Pwned! » dont l’arrière-plan est une suite de blocs de 8 bits. Chaque bloc est un caractère ASCII. Une fois décodé, le texte donne :

> A picture is worth 1000 words but metadata is worth more

L’indice est clair : le secret est dans les **métadonnées**, pas dans l’image visible. Une capture d’écran perd toutes les métadonnées, il faut donc retrouver le fichier original sur le site.

L’image provient d’un fichier SVG hébergé dans le dépôt GitHub `OsintDojo/public`, au commit `3f17840…` :

- Auteur du commit : `OsintDojo`, le 13 mai 2021, message « Add files via upload ».
- Fichiers ajoutés : `SakuraLogo.png`, `sakurapwnedletter.svg`, `taunt.png`.

**Piège PowerShell.** `curl -O URL` échoue, car `curl` est un alias de `Invoke-WebRequest` et `-O` n’y existe pas. Il faut utiliser :

```powershell
curl.exe -O https://raw.githubusercontent.com/OsintDojo/public/3f178408909bc1aae7ea2f51126984a8813b0901/sakurapwnedletter.svg
```

## 2. Métadonnées du SVG

Un SVG est un fichier texte XML, on peut donc le fouiller directement :

```powershell
Select-String -Path .\sakurapwnedletter.svg -Pattern "export-filename|docname"
```

Résultats :

- Le fichier a été créé avec Inkscape 0.92.5.
- Il ne contient ni texte caché, ni image intégrée, ni base64, ni calque masqué. Le bloc `<metadata>` est vide.
- Inkscape a toutefois laissé des **chemins d’export** :
  - `/home/SakuraSnowAngelAiko/Desktop/pwnedletter.png` : le nom d’utilisateur **SakuraSnowAngelAiko**.
  - `/home/sin/Desktop/OSINTDOJO/osintdojosticker.png` : un élément réutilisé, d’un autre utilisateur.

On tient un pseudo à pister.

## 3. Le compte GitHub

Le profil `github.com/SakuraSnowAngelAiko` existe. Ses dépôts publics :

- `IO`, `ETH` et `PGP` (« PGP Keys »), les deux derniers mis à jour le **23 janvier 2021**.
- Des forks liés au minage : `ethminer`, `xmrig`, `cpuminer-multi`, ainsi que `bitcoin` et `Mailpile`.

Le thème est la cryptomonnaie et le minage, ce qui oriente la recherche vers un portefeuille.

## 4. Clé PGP : l’adresse e-mail

Le dépôt `PGP` contient une clé publique. On la décode avec GnuPG :

```bash
gpg --show-keys --keyid-format long --with-fingerprint key.asc
```

| Élément | Valeur |
|---|---|
| Type | RSA 3072 bits |
| Créée le | 23 janvier 2021 |
| Expirée le | 22 janvier 2023 |
| Empreinte | `A651 9F27 3BF8 8E91 26B0 F4C5 ECDD 0FD2 9411 0450` |
| Identifiant (UID) | `SakuraSnowAngel83@protonmail.com` |

**E-mail de l’attaquant : `SakuraSnowAngel83@protonmail.com`.** La clé ne contient aucun nom réel, seulement l’adresse.

## 5. Holehe : où l’e-mail est utilisé

```powershell
holehe SakuraSnowAngel83@protonmail.com
```

Seuls les `[+]` sont fiables : l’adresse existe sur **Twitter/X**, **Spotify** et **ProtonMail**. Les `[x]` (limite de requêtes) et `[!]` (erreur) ne prouvent rien, et un `[-]` n’est pas non plus une certitude.

Holehe a affiché une date de création ProtonMail en 2026, alors que la clé PGP indique janvier 2021. La date de holehe est donc peu fiable, et la clé fait foi.

## 6. Dépôt ETH : le portefeuille

Le fichier actuel `miningscript` ne contient qu’un modèle :

```
stratum://ethwallet.workerid:password@miningpool:port
```

Il s’agit du format d’exemple du README d’`ethminer`, avec des mots de remplacement. Mais le dépôt a deux commits, et l’historique Git garde l’ancienne version :

```bash
git clone https://github.com/SakuraSnowAngelAiko/ETH
cd ETH
git log -p --all
```

| Commit | Heure (23/01/2021) | Contenu de `miningscript` |
|---|---|---|
| `5d83f7b` « Create miningscript » | 12:44 | `stratum://0xa102397dbeeBeFD8cD2F73A89122fCdB53abB6ef.Aiko:pswd@eu1.ethermine.org:4444` |
| `d507757` « Update miningscript » | 12:45 | Modèle vide (valeurs effacées) |

L’attaquant a effacé ses informations une minute après les avoir publiées, mais Git les conserve.

- **Portefeuille : `0xa102397dbeeBeFD8cD2F73A89122fCdB53abB6ef`**
- Worker : `Aiko`
- Pool : `eu1.ethermine.org`, port `4444`

La casse de l’adresse est une somme de contrôle (EIP-55) : il faut la recopier exactement.

## 7. Blockchain : pool et autre cryptomonnaie

Les transactions d’un portefeuille sont publiques : `https://etherscan.io/address/0xa102397dbeeBeFD8cD2F73A89122fCdB53abB6ef`.

- **Pool de minage le 23/01/2021 UTC : Ethermine.** Les paiements entrants de cette date viennent d’une adresse étiquetée Ethermine. Cela correspond au pool de la configuration retrouvée dans Git.
- **Autre cryptomonnaie : Tether (USDT).** Elle apparaît dans l’onglet *Token Transfers (ERC-20)*, l’ETH étant la monnaie native du réseau et n’y figurant pas.

> **À noter :** ces deux réponses reposent sur des write-ups publics de ce challenge. Je n’ai pas pu ouvrir Etherscan moi-même. Vérifie-les sur l’explorateur et ajoute une capture d’écran avant de publier ce document.

## 8. Pièges et leçons

- Une **capture d’écran** ne contient pas les métadonnées : il faut retrouver le fichier original.
- Un **SVG** est du texte : une simple recherche suffit à lire ses attributs.
- Les chemins d’export d’un logiciel (ici Inkscape) peuvent révéler un **nom d’utilisateur**.
- Une ligne qui semble propre peut avoir été **nettoyée** : toujours lire l’**historique Git**.
- Une ligne `stratum://ethwallet…` sans valeurs réelles est un **modèle**, pas une donnée.
- Dans holehe, seuls les `[+]` comptent ; les erreurs et les limites de requêtes ne prouvent rien.
- Cette enquête s’appuie sur des données publiques d’un **personnage de challenge**. Le vrai nom de la personne n’apparaît dans aucun des éléments analysés ici.

## Outils utilisés

PowerShell (`curl.exe`, `Select-String`), `git`, `gpg`, `holehe`, GitHub, Etherscan.