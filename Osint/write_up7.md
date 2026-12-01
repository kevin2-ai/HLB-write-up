# Write-up — Géolocalisation d'une image (OSINT)

## 1. Présentation du challenge

**Objectif :** déterminer où une photographie a été prise en exploitant les indices visuels et les métadonnées EXIF du fichier.

L'image étudiée représente une propriété entourée d'un mur et d'une grille métallique. On remarque également un portail en bois et une plaque portant l'inscription **« The Rectory »**.

## 2. Première analyse visuelle

Avant d'examiner les métadonnées, plusieurs indices peuvent être relevés :

- Une propriété résidentielle ou institutionnelle.
- Une architecture avec un toit en tuiles rouges.
- Une végétation dense.
- Une plaque portant l'inscription « The Rectory ».
- Un autocollant de sécurité ADT sur le pilier du portail.

Ces éléments peuvent aider à identifier la région ou le bâtiment, mais ne suffisent pas à déterminer précisément le lieu.

## 3. Extraction des métadonnées EXIF

Les métadonnées EXIF peuvent contenir différentes informations :

- La date et l'heure de prise de vue.
- Le fabricant et le modèle de l'appareil photo.
- Les coordonnées GPS.
- Le logiciel utilisé pour modifier l'image.

Pour cette analyse, l'outil recommandé est **ExifTool**.

### Afficher toutes les métadonnées

```bash
exiftool -a -G1 -s image.jpg
```

### Extraire uniquement les informations GPS

```bash
exiftool -gps:all image.jpg
```

### Afficher la date de prise de vue

```bash
exiftool -DateTimeOriginal image.jpg
```

## 4. Identification des coordonnées GPS

Les coordonnées relevées dans les métadonnées de l'image sont :

| Champ | Valeur |
|---|---|
| GPSLatitude | 26° 12′ 14,76″ |
| GPSLongitude | 28° 02′ 50,28″ |

La conversion en degrés décimaux donne :

- Latitude : `26.2041`
- Longitude : `28.0473`

En interprétant ces coordonnées comme une latitude sud et une longitude est, on obtient :

```text
Latitude  : -26.2041
Longitude : 28.0473
```

## 5. Géolocalisation sur une carte

Pour visualiser les coordonnées, on peut utiliser OpenStreetMap.

Lien direct :

https://www.openstreetmap.org/?mlat=-26.2041&mlon=28.0473#map=18/-26.2041/28.0473

Le point obtenu se situe dans le secteur de **Johannesburg, en Afrique du Sud**.

Il est important de comparer les coordonnées avec les indices visuels de la photographie pour confirmer la localisation.

## 6. Conversion des coordonnées GPS

Lorsque les coordonnées sont exprimées en degrés, minutes et secondes (DMS), elles doivent être converties en degrés décimaux (DD).

La formule est :

```text
Degrés décimaux = Degrés + (Minutes / 60) + (Secondes / 3600)
```

Pour une latitude sud ou une longitude ouest, le résultat doit être négatif.

Exemple :

```text
26° 12′ 14,76″

26 + (12 / 60) + (14,76 / 3600)

= 26.2041
```

## 7. Outils utilisés

| Outil | Utilité |
|---|---|
| ExifTool | Extraction et analyse des métadonnées EXIF |
| OpenStreetMap | Visualisation des coordonnées GPS |
| Google Maps | Vérification géographique |
| Metadata2Go | Consultation des métadonnées en ligne |

Liens utiles :

- ExifTool : https://exiftool.org/
- OpenStreetMap : https://www.openstreetmap.org/
- Metadata2Go : https://www.metadata2go.com/

## 8. Conclusion

Cette investigation OSINT montre qu'il est possible de retrouver des informations géographiques à partir des métadonnées d'une image.

L'analyse visuelle a permis de relever plusieurs indices, notamment l'inscription « The Rectory ».

L'extraction des métadonnées EXIF a ensuite fourni des coordonnées GPS correspondant, selon l'interprétation retenue, au secteur de Johannesburg, en Afrique du Sud.

Cette méthode démontre l'importance des métadonnées dans les investigations numériques et la géolocalisation d'images.

**Compétences mobilisées :**
- OSINT (Open Source Intelligence).
- Analyse des métadonnées EXIF.
- Extraction de coordonnées GPS.
- Conversion DMS vers DD.
- Géolocalisation cartographique.
- Recoupement d'indices visuels et techniques.

**Remarque :** les références d'hémisphère GPS (Sud/Nord et Est/Ouest) doivent être vérifiées dans les métadonnées originales avant de considérer les coordonnées comme une preuve définitive.