# Introduction : cookies et méthodes GET / POST

Avant de regarder les deux exemples de vulnérabilités ci-dessous, voici le contexte nécessaire pour les comprendre.

## A. Client et serveur

- **Client** : le navigateur de l'utilisateur. C'est lui qui envoie les requêtes.
- **Serveur** : la machine distante qui répond. Tout ce qui est stocké côté client (cookies, HTML, JavaScript) peut être lu, et parfois modifié, par l'utilisateur lui-même.

## B. Les méthodes GET et POST

| | GET | POST |
|---|---|---|
| **Rôle** | Demander une information | Envoyer des données |
| **Où voyagent les données** | Dans l'URL (visible, gardée dans l'historique) | Dans le corps de la requête (pas dans l'URL) |
| **Exemple** | Une recherche, l'ouverture d'une page | Un formulaire de connexion, l'envoi d'un mot de passe |

⚠️ POST n'est pas automatiquement sécurisé : sans HTTPS, ou avec un proxy comme Burp Suite, les données envoyées en POST restent lisibles et modifiables.

## C. Les cookies

Un cookie est une petite information envoyée par le serveur, que le navigateur du client **stocke** et **renvoie automatiquement** à chaque requête suivante vers ce site. Il sert généralement à garder une utilisateur connecté (session) ou à retenir une préférence.

- Un cookie a toujours un **nom** et une **valeur**.
- Il est stocké **côté client** : l'utilisateur peut le consulter et le modifier (via F12, ou un proxy).
- Le serveur **doit vérifier** ce qu'il reçoit, et ne jamais faire une confiance aveugle à la valeur d'un cookie.
- Trois protections existent et doivent être vérifiées : `HttpOnly` (empêche le JavaScript de lire le cookie), `Secure` (envoi uniquement en HTTPS), `SameSite` (limite l'envoi depuis un autre site).

⚠️ Un cookie **encodé** (par exemple en Base64) n'est **pas protégé** : l'encodage change la forme d'une donnée, pas l'accès à celle-ci. Il n'y a pas de clé secrète, donc n'importe qui peut le décoder. Seul un vrai **chiffrement avec clé** protège une donnée.

---

Les deux exemples ci-dessous montrent concrètement comment ces notions sont exploitées quand elles sont mal appliquées.

---

# 1-2 Cookie Monster Secret Recipe : secret encodé en Base64 dans un cookie

| Champ | Valeur |
|-------|--------|
| **Plateforme** | picoCTF (picoGym), picoCTF 2025 |
| **Topic** | _Web Exploitation (cookies)_ |
| **Niveau** | ☑ Easy |
| **Lien du lab** | https://play.picoctf.org/practice (défi : Cookie Monster Secret Recipe) |
| **Date** | 26/11/2026 |
| **Outils** | Navigateur (F12 : Network, Cookies), CyberChef (From Base64) |
| **Résolu** | ☑ Avec aide (guidé par un coach, indices sans solution) |
| **Enregistrement de la séance** | https://drive.google.com/file/d/1_-yVQXgRajtKRiA9g36XeUKF7wfNhFFS/view?usp=sharing |

---

## 1. Objectif du lab

Retrouver la recette secrète cachée par « Cookie Monster » sur le site du défi, puis soumettre le flag.

## 2. Rappel théorique

- **Vulnérabilité** : Exposition de données sensibles : un secret est stocké dans un cookie, donc chez le client, simplement encodé en Base64. Le Base64 est un encodage, pas un chiffrement : il n'y a pas de clé, n'importe qui peut le décoder.
- **Cause racine** : Le développeur a cru que « encodé » voulait dire « protégé ». Le secret est placé dans un cookie que le navigateur de l'utilisateur stocke et peut lire. Un cookie devrait contenir seulement un identifiant aléatoire, et le vrai secret devrait rester côté serveur.
- **Impact potentiel** : confidentialité (lecture du secret). Si le cookie contenait aussi un rôle ou une identité, l'intégrité serait en jeu.

## 3. Reconnaissance

Le site proposait un formulaire de connexion. J'ai testé des valeurs au hasard en observant l'onglet Network (F12), puis j'ai regardé les cookies.

- Point d'entrée repéré : `Formulaire de connexion (requête POST)`
- Comportement normal : `POST envoyé, Status Code 200, la page se recharge sans redirection`
- Comportement anormal observé : `Un cookie nommé secret_recipe apparaît dans les Response Cookies, avec une valeur terminée par "==" (signe du Base64)`

## 4. Évaluation du risque (si cette faille existait en production)

| Critère | Évaluation |
|---------|------------|
| Facilité d'exploitation | Facile (F12 + CyberChef, aucune compétence avancée) |
| Authentification requise | Non |
| Impact | Moyen à élevé (selon le secret exposé) |
| Gravité globale | Moyenne à importante |

## 5. À retenir

- 💡 Leçon principale : Encodage ≠ chiffrement. Tout ce qui est stocké côté client (cookie, HTML, JavaScript) peut être lu par l'utilisateur.
- 🔁 Technique réutilisable : Oui. Toujours regarder les cookies (F12 > Application) et décoder les valeurs suspectes (`==` à la fin = Base64 probable). Uniquement sur des labs et des défis CTF.
- ❓ Question restée ouverte : Quels drapeaux de cookie (HttpOnly, Secure, SameSite) étaient activés sur ce site ? (instance expirée avant vérification)

## 6. Références

- Cours de l'Academy : https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies
- OWASP : A02 Cryptographic Failures, https://owasp.org/Top10/A02_2021-Cryptographic_Failures/
- Autres ressources utiles : CWE-315 (stockage en clair dans un cookie), https://cwe.mitre.org/data/definitions/315.html ; CyberChef, https://gchq.github.io/CyberChef/

## 7. Solution

- Cookie : `secret_recipe`
- Encodage : Base64 (From Base64 dans CyberChef)
- Flag : `academy{c00k1e_m0nster_...}` *(masqué partiellement, flag complet dans le dépôt privé)*

## 8. Explication pour l'équipe

**C'est quoi, cette faille ?**
Le site stocke un secret (la « recette ») dans un cookie, donc directement dans le navigateur de l'utilisateur. Pour le cacher un peu, il l'a converti en Base64. Le problème : le Base64 n'est **pas** un chiffrement, c'est juste une autre façon d'écrire le même texte. Il n'y a pas de clé secrète, donc n'importe qui peut le reconvertir en texte lisible en deux clics.

**Ce qui a été fait (étapes de l'attaque)**
1. Ouverture du site, repérage d'un formulaire de connexion.
2. Inspection des cookies avec F12 (Application > Cookies) : découverte d'un cookie `secret_recipe`.
3. Reconnaissance du Base64 grâce au `==` à la fin de la valeur et au mélange majuscules/minuscules/chiffres.
4. Décodage avec CyberChef (opération `From Base64`) : le secret apparaît en clair.

**Comment corriger ça (remédiation)**
- Ne jamais mettre une information sensible dans un cookie, même encodée.
- Stocker uniquement un identifiant aléatoire et imprévisible dans le cookie (comme un numéro de session), et garder le vrai contenu (la recette) côté serveur, associé à cet identifiant.
- Si une donnée doit vraiment être protégée côté client, utiliser un **vrai chiffrement avec clé** et non un simple encodage, et activer les protections `HttpOnly` / `Secure` sur le cookie.

# Author : Josias

---

# 1-3 User role controlled by request parameter (cookie tampering)

| Champ | Valeur |
|-------|--------|
| **Plateforme** | PortSwigger Web Security Academy |
| **Topic** | _Access control / Authentification_ |
| **Niveau** | ☑ Apprentice |
| **Lien du lab** | https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter |
| **Date** | 02/12/2026 |
| **Outils** | Navigateur (F12 : Network, Application/Cookies) |
| **Résolu** | ☑ Avec aide (guidé par un coach, indices sans solution) |
| **Enregistrement de la séance** | https://drive.google.com/file/d/1_-yVQXgRajtKRiA9g36XeUKF7wfNhFFS/view?usp=sharing |

---

## 1. Objectif du lab

Se connecter avec le compte utilisateur `wiener`, puis accéder au panneau d'administration et supprimer l'utilisateur `carlos`, alors que le compte `wiener` n'a normalement aucun droit administrateur.

## 2. Rappel théorique

- **Vulnérabilité** : Contrôle d'accès cassé (*Broken Access Control*) : le rôle de l'utilisateur (administrateur ou non) est déterminé par la valeur d'un cookie (`Admin`), au lieu d'être vérifié côté serveur à partir d'une source fiable (base de données, session serveur).
- **Cause racine** : Le cookie est stocké côté client, donc l'utilisateur peut le lire et le modifier librement (via F12 ou un proxy comme Burp Suite). Le serveur fait confiance à cette valeur sans la revérifier à chaque requête sensible.
- **Impact potentiel** : intégrité et confidentialité. Un simple utilisateur peut obtenir les droits d'un administrateur et agir à sa place (ici, supprimer un compte).

## 3. Reconnaissance

Après connexion avec `wiener` / `peter`, j'ai observé les cookies envoyés par le site dans F12 → Application → Cookies.

- Point d'entrée repéré : `Cookies du site, onglet F12 Application > Cookies`
- Comportement normal : `Cookie "session" (identifiant de connexion) + cookie "Admin" avec la valeur "false"`
- Comportement anormal observé : `Le nom du cookie "Admin" évoque directement un droit ; sa valeur "false"/"true" est modifiable manuellement dans le navigateur`

## 4. Évaluation du risque (si cette faille existait en production)

| Critère | Évaluation |
|---------|------------|
| Facilité d'exploitation | Très facile (modification d'un cookie via F12, aucun outil avancé requis) |
| Authentification requise | Oui (un compte utilisateur basique suffit) |
| Impact | Critique (élévation de privilèges jusqu'à administrateur) |
| Gravité globale | Critique |

## 5. À retenir

- 💡 Leçon principale : Ne jamais faire confiance à une donnée stockée côté client (cookie, champ caché, paramètre d'URL) pour décider d'un droit d'accès. Le contrôle de rôle doit toujours être vérifié côté serveur.
- 🔁 Technique réutilisable : Oui — à chaque connexion sur un lab ou un défi, vérifier systématiquement les cookies pour repérer un nom évoquant un rôle ou un droit (`Admin`, `role`, `isAdmin`...), puis tester sa modification.
- ❓ Question restée ouverte : Comment le développeur devrait-il corriger la faille concrètement (stocker le rôle en session côté serveur, vérifier le rôle à chaque requête vers /admin) ? (recherche personnelle à approfondir)

## 6. Références

- Cours de l'Academy : https://portswigger.net/web-security/access-control
- OWASP : A01 Broken Access Control, https://owasp.org/Top10/A01_2021-Broken_Access_Control/
- Autres ressources utiles : CWE-565 (Reliance on Cookies without Validation and Integrity Checking), https://cwe.mitre.org/data/definitions/565.html

## 7. Solution

- Identifiants de connexion : `wiener` / `peter`
- Cookie modifié : `Admin` → valeur changée de `false` à `true` (via F12 → Application → Cookies)
- Résultat : accès au panneau `/admin`, possibilité de supprimer l'utilisateur `carlos`

## 8. Explication pour l'équipe

**C'est quoi, cette faille ?**
C'est une faille de **contrôle d'accès** : le site décide si un utilisateur est administrateur en lisant un simple cookie nommé `Admin`, avec la valeur `true` ou `false`. Or un cookie est stocké **chez l'utilisateur**, dans son propre navigateur : il peut donc le lire et le modifier à volonté, exactement comme on changerait soi-même un ticket qu'on nous a donné.

**Ce qui a été fait (étapes de l'attaque)**
1. Connexion au site avec un compte normal (`wiener` / `peter`), sans droit particulier.
2. Inspection des cookies avec F12 (Application > Cookies) : repérage d'un cookie `Admin` avec la valeur `false`.
3. Modification manuelle de cette valeur en `true` directement dans F12, puis rechargement de la page.
4. Accès réussi à la page `/admin`, réservée normalement aux administrateurs.

**Comment corriger ça (remédiation)**
- Ne jamais déterminer un rôle ou un droit à partir d'une donnée modifiable côté client (cookie, paramètre d'URL, champ caché de formulaire).
- Stocker le rôle de l'utilisateur côté serveur (en base de données, lié à son compte), et le relire côté serveur à chaque requête vers une page sensible comme `/admin`.
- Appliquer le principe du **moindre privilège** : vérifier à chaque action sensible, pas seulement à la connexion, que l'utilisateur a bien le droit de la faire.

# Author : Josias