# Write-up – Analyse réseau SMB

## Question 2 – Retrouver la première URL

### Objectif
Identifier la première URL présente dans les identifiants enregistrés dans le profil Chrome récupéré depuis le trafic réseau.

### Étapes de résolution

1. Ouvrir le fichier `traffic.pcapng` dans Wireshark.
2. Filtrer le trafic SMB avec :

   ```wireshark
   smb2
   ```

3. Repérer le transfert du fichier contenant les données chiffrées.
4. Récupérer le fichier `transfer.exe` ainsi que les données transférées.
5. Analyser le programme `transfer.exe` pour retrouver les paramètres nécessaires au déchiffrement.
6. Déchiffrer les données et extraire l'archive `decrypted.zip`.
7. Dans l'archive, retrouver le fichier :

   ```text
   AppData/Local/Google/Chrome/User Data/Default/Login Data
   ```

8. Ouvrir le fichier `Login Data` avec SQLite et examiner la table `logins`.

   ```sql
   SELECT origin_url, username_value
   FROM logins;
   ```

### Résultat

La première entrée correspond à :

```text
https://mysecuresite.thm/
```

---

## Question 4 – Retrouver la deuxième URL

### Objectif
Identifier la deuxième URL enregistrée dans la base de données des identifiants Chrome.

### Étapes de résolution

1. Utiliser le même fichier `Login Data` extrait précédemment.
2. Ouvrir la base de données avec SQLite.
3. Exécuter la requête suivante :

   ```sql
   SELECT origin_url, username_value
   FROM logins;
   ```

4. Examiner la deuxième entrée retournée par la requête.

### Résultat

La deuxième entrée correspond à :

```text
https://worksite.thm/
```

---

## Conclusion

L'analyse du trafic SMB a permis de récupérer les données transférées sur le réseau. Après déchiffrement et extraction de l'archive, le fichier `Login Data` du navigateur Chrome a été retrouvé.

L'analyse de sa table `logins` avec SQLite a permis d'identifier les deux URL recherchées.

**Outils utilisés :**
- Wireshark
- SQLite
- Python
- `transfer.exe`
- Déchiffrement AES-256-CBC