# Write-up : Investigation OSINT – Expansion internationale

## 1. Contexte et énoncé

L'objectif de cette étape est d'identifier un bâtiment historique situé à proximité d'un monument emblématique visible sur une photographie, puis de traduire son nom en anglais pour valider le drapeau au format `THM{Landmark}`.

### Indices fournis
* Une photographie montrant une grande flèche métallique en milieu urbain.
* Le bâtiment recherché se situe à droite du monument sur la photo.
* Ce bâtiment a joué un rôle majeur dans la lutte pour l'indépendance d'un pays.
* Des inscriptions sur sa façade indiquent son nom.

---

## 2. Méthodologie et résolution

### Étape 1 : Identification du monument et géolocalisation
En observant l'image, on distingue une immense aiguille en acier inoxydable s'élevant au-dessus des immeubles. Une recherche d'image inversée (via **Google Lens** ou **TinEye**) combinée à l'observation des bannières de rue (*« DUBLIN »*, *« AT THE HEART OF THE CITY »*) permet d'identifier immédiatement le monument :
* **Monument :** Spire of Dublin (*Monument of Light*)
* **Localisation :** O'Connell Street, Dublin, Irlande

### Étape 2 : Orientation et analyse de l'environnement
Pour déterminer quel bâtiment se trouve « à droite » du monument depuis cet angle précis, il est nécessaire d'orienter la prise de vue via **Google Maps / Street View** :
* Les bannières bleues avec le logo de Dublin indiquent que le photographe se situe dans une rue perpendiculaire à O'Connell Street, plus précisément sur **North Earl Street**, en regardant vers l'ouest.
* En se plaçant dans cette perspective sur Street View, l'imposant bâtiment situé directement sur la droite (de l'autre côté d'O'Connell Street) est le bureau de poste central de Dublin.

### Étape 3 : Vérification historique et traduction
* **Rôle historique :** Ce bâtiment a servi de quartier général aux insurgés lors de l'**insurrection de Pâques 1916** (*Easter Rising*), un événement fondateur dans la lutte pour l'indépendance de l'Irlande.
* **Inscriptions :** Sur le fronton de la façade figure l'inscription en gaélique irlandais : *Ard-Oifig an Phoist*.
* **Traduction :** Traduit en anglais, ce nom correspond à **General Post Office**.

---

## 3. Drapeau (Flag)

En respectant le format demandé (`THM{Landmark}`), le drapeau final est :

```text
THM{General Post Office}
```
