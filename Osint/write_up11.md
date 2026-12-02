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
| BSSID du Wi-Fi maison | `84:AF:EC:34:FC:F8` | WiGLE, via le SSID `DK1F-G` (write-up public) |
| Aéroport proche de la photo avant le vol | DCA (Washington National) | Tweet de cerisiers avec le Washington Monument |
| Dernière escale | HND (Tokyo-Haneda) | Photo du salon JAL Sakura Lounge |
| Lac sur la carte du vol de retour | Inawashiro | Capture satellite (Japon) |
| Ville considérée comme « domicile » | Hirosaki (Aomori) | Localisation du Wi-Fi maison sur WiGLE |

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

## 8. Twitter : le message moqueur

Une capture montre le profil de l’attaquant sur Twitter/X :

- Nom et pseudo : **Aiko Abe**, `@AikoAbe3`.
- Bio : « Senior SDE », « Former @Microsoft » (affirmations non vérifiées).
- Inscription : **janvier 2021**.
- Deux messages moqueurs, dont « You won’t catch me BTW. I’m already heading back home ». L’heure est 5:50 PM, sans date ni fuseau.

Cette capture correspond sans doute au fichier `taunt.png` du commit de départ. Les indices sont cohérents avec la piste : « Aiko » est le worker du script de minage, et janvier 2021 est la date de la clé PGP et des dépôts GitHub. Le pseudo `@AikoAbe3` est probablement ancien : le compte actuel se retrouve en le cherchant sur X et dans la Wayback Machine. L’annonce « heading back home » indique que les tweets suivants racontent son voyage de retour.

## 9. Wi-Fi maison : SSID et BSSID

- Le **SSID** (nom du réseau) du Wi-Fi maison est `DK1F-G`. Il apparaît sur un site « paste » du dark web où l’attaquant enregistrait ses réseaux et ses mots de passe, dont l’URL se complète avec un hash MD5 visible dans les publications du challenge (d’après les write-ups publics).
- Le **BSSID** est l’adresse MAC du point d’accès, par exemple `A4:2B:B0:1C:9F:3E`. Contrairement au SSID, il est unique pour chaque borne.
- **WiGLE** (`wigle.net`) associe des BSSID et des SSID à des coordonnées GPS. Recherche avancée : SSID `DK1F-G`, puis zoom sur le dernier point restant de la carte.

Résultat d’après un write-up public : BSSID **`84:AF:EC:34:FC:F8`**, situé à **Hirosaki**. À confirmer sur WiGLE avant de publier.

## 10. Le voyage de retour

Les tweets suivants racontent le trajet de l’attaquant, de Washington vers le nord du Japon.

### 10.1 Aéroport proche de la photo avant l’embarquement : DCA

Un tweet montre des cerisiers en fleurs avec, au loin, un grand obélisque blanc : le **Washington Monument**. L’aéroport le plus proche est le **Ronald Reagan Washington National Airport**, code **DCA**. La vérification se fait dans Google Maps.

### 10.2 Dernière escale : HND

Une photo montre un salon portant l’inscription « JAL First Class Lounge Sakura Lounge ». Une recherche d’image inversée (Google Lens) et une recherche sur ce salon mènent à l’aéroport de **Tokyo-Haneda**, code **HND**.

### 10.3 Lac visible sur la carte du vol : Inawashiro

L’attaquant a publié une capture satellite vue d’avion. En la lisant :

1. L’île en haut à gauche, en deux masses reliées par un étroit passage, est l’**île de Sado**.
2. La mer à gauche est la mer du Japon, l’océan à droite est le Pacifique : on survole le nord de **Honshu**.
3. Le grand lac sombre et presque rond, au milieu des montagnes, est le **lac Inawashiro** (préfecture de Fukushima).

Un write-up public donne la même réponse. Vérification : Google Maps en vue satellite.

## 11. Ville « domicile » : Hirosaki

Tous les indices convergent vers le nord du Japon :

- Le **Wi-Fi maison** `DK1F-G` est localisé à Hirosaki sur WiGLE.
- Le site « paste » contient aussi un réseau portant le nom de la ville.
- Le trajet passe par Haneda puis survole le nord de Honshu, en direction d’**Aomori**.

Réponse : **Hirosaki**, préfecture d’Aomori.

> **À noter :** les réponses des sections 9, 10.1, 10.2 et 11 reposent sur des write-ups publics. Je n’ai pas rejoué moi-même les recherches WiGLE, Google Lens et Maps. Seule l’identification du lac (10.3) vient de ma lecture de la capture. Vérifie chaque étape et ajoute des captures d’écran avant de publier.

## 12. Pièges et leçons

- Une **capture d’écran** ne contient pas les métadonnées : il faut retrouver le fichier original.
- Un **SVG** est du texte : une simple recherche suffit à lire ses attributs.
- Les chemins d’export d’un logiciel (ici Inkscape) peuvent révéler un **nom d’utilisateur**.
- Une ligne qui semble propre peut avoir été **nettoyée** : toujours lire l’**historique Git**.
- Une ligne `stratum://ethwallet…` sans valeurs réelles est un **modèle**, pas une donnée.
- Dans holehe, seuls les `[+]` comptent ; les erreurs et les limites de requêtes ne prouvent rien.
- Un **BSSID** est une adresse MAC unique, qui peut être localisée sur WiGLE. Un SSID seul est moins fiable, car plusieurs bornes peuvent porter le même nom.
- Une **photo** contient souvent un repère connu (ici le Washington Monument) : une recherche d’image inversée et une carte suffisent à la situer.
- Pour une **carte satellite**, identifier d’abord les repères évidents (île de Sado, deux mers) permet de repérer le lac.
- Aucune piste ne suffit seule : c’est le **recoupement** (Wi-Fi, nom de réseau, trajet) qui confirme la ville.
- Cette enquête s’appuie sur des données publiques d’un **personnage de challenge**. Le vrai nom de la personne n’apparaît dans aucun des éléments analysés ici.

## Outils utilisés

PowerShell (`curl.exe`, `Select-String`), `git`, `gpg`, `holehe`, GitHub, Etherscan, WiGLE, Google Maps, Google Lens (recherche d’image inversée), Wayback Machine.