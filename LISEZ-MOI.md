# Ecom Growth Studio : site vitrine

Une seule page, en français et en arabe, où le client voit **tout de suite** tous les services et les prix, et commande en un clic sur **Instagram** ou **WhatsApp**. Pas de formulaire, pas de compte, pas de base de données.

- Adresse du site : https://ademboumella.github.io/ecomgrowthstudio/
- Hébergement : GitHub Pages (gratuit)

## Liens utiles

| Lien | Ce qu'il ouvre |
|---|---|
| `https://ademboumella.github.io/ecomgrowthstudio/` | le site (français, ou arabe si le téléphone est en arabe) |
| `…/ecomgrowthstudio/?lang=ar` | le site directement en arabe |
| `…/ecomgrowthstudio/#voix-off` | le site ouvert directement sur la voix off (pour la pub Voice Over) |
| `#sponsoring`, `#montage-video`, `#sites-web`, `#services-etudiants`, `#applications-logiciels` | les autres services |

## Modifier un prix, un service, un texte

Tout est dans `index.html`, en haut du script, dans la partie **« À MODIFIER ICI »** :

- `CONTACT` : compte Instagram, numéro WhatsApp, téléphone, email ;
- `SERVICES` : nom, description, prix et formules de chaque service, en français (`fr`) et en arabe (`ar`) ;
  - prix fixe : `price: { now: 1000, old: 1500 }` (`old` = prix barré, facultatif) ;
  - prix selon le budget du client : `price: "budget"` ;
  - prix sur devis : `price: "quote"` ;
- `WORKS` : les réalisations (vidéos et images du dossier `assets`) ;
- `FAQ` : les questions fréquentes.

## Publier une modification

Dans ce dossier :

```powershell
git add -A
```
```powershell
git commit -m "Mise à jour des prix"
```
```powershell
git push
```

Le site en ligne se met à jour tout seul en une minute environ.

## Contenu du dossier `assets`

- `logo.png`, `favicon.png`, `apple-touch-icon.png`, `icon-512.png` : le logo rond EG ;
- `og.jpg` : l'image qui s'affiche quand on partage le lien (WhatsApp, Facebook, Instagram) ;
- `pub-voice-over.mp4`, `pub-ta-boutique.mp4`, `reel-etudiants.mp4` (+ leurs images `.jpg`) : les vidéos des réalisations, compressées pour le web ;
- `voix-darija.mp3` : l'extrait de voix off en Darija (vraie voix, sans IA) ;
- `smartmenu-*.jpg` : captures de l'application SmartMenu.
