# 🏉 Compo Rugby

Application de bureau pour créer la **composition d'équipe** de rugby et générer la **vidéo (MP4)**, le **GIF** et l'**affiche (JPG)**, avec les photos des joueurs, le logo et la musique.

## 📥 Téléchargement

Les fichiers sont hébergés sur le **Nuage** (nuage.apps.education.fr). Cliquez sur le lien correspondant à votre système :

| Version | Lien Nuage | Fichier | Plateforme |
|---------|-----------|---------|-----------|
| Windows | [Télécharger](https://nuage03.apps.education.fr/index.php/s/DTCHLaKGgHFAxSF) | `CompoRugby.exe` (~155 Mo) | Windows 10/11 (portable, sans installation) |
| Linux   | [Télécharger](https://nuage03.apps.education.fr/index.php/s/K3WmqwL2LnRDfqn) | `CompoRugby.AppImage` (~220 Mo) | Linux 64 bits (portable, sans installation) |

> ⚠️ Les liens proviennent de partages Nuage : ils peuvent expirer. Si un lien ne marche plus, demandez un nouveau partage à l'administrateur.

## 🚀 Utilisation

1. **Lancez** l'application (fichier `.exe` sous Windows, `.AppImage` sous Linux).
2. **Renseignez** les prénoms et noms des joueurs (1 à 15 titulaires + 16 à 23 remplaçants), cochez le capitaine (**CAP**).
3. **Photos** : placez une photo par joueur dans le dossier `photos/` **à côté du programme**, nommée `prenom_nom.jpg` (accents et majuscules ignorés, `.jpg/.png/.webp/.gif` acceptés).
4. **Logo / fond** : placez l'image dans le dossier `fonds/`.
5. **Musique** (facultatif) : placez un fichier audio dans le dossier `musiques/` (`.mp3/.m4a/.wav/.ogg/.flac/.aac/.opus/.wma`).
6. Cliquez **🎬 Enregistrer** : l'application produit la **vidéo MP4** (avec musique), le **GIF** et l'**affiche JPG** dans le dossier `videos/`.

## 🧩 Ordre des vagues (présentation animée)

1. Première ligne (1·2·3) → 2. Deuxième ligne (4·5) → 3. Troisième ligne (6·8·7) → 4. Demi & ouvreur (9·10) → 5. Centres (12·13) → 6. Ailiers & arrière (11·15·14) → 7. Remplaçants (16·17·18·19) → 8. Remplaçants (20·21·22·23) → 9. Composition complète.

## 🖼️ Affiche finale

Sections disposées **à la verticale** (composition d'équipe), libellées (Première ligne, Deuxième ligne…), photos rondes avec **badge de numéro** et **prénom sous la photo**.
- Affiche **JPG** : format portrait (800×1200).
- Vidéo **MP4** : paysage (1280×800).

## 📁 Dossiers (à côté de l'application au lancement)

- `photos/` — photos des joueurs (`prenom_nom.jpg`)
- `fonds/` — logo et image de fond
- `musiques/` — musique de la vidéo
- `videos/` — exports (MP4, GIF, JPG)

Cette page (fichiers `index.html` + `README.md`) est le contenu léger destiné à la forge : les gros fichiers restent sur le Nuage.
