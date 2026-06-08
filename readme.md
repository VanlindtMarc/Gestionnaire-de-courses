# 🛒 Liste de courses partagée

Application web simple pour gérer une liste de courses partagée sur le réseau local.
Chaque ordinateur du réseau peut ajouter, modifier et supprimer des articles en temps quasi réel.

## Caractéristiques

- **Sans dépendance à installer** : utilise uniquement Node.js et SQLite (intégré à Node ≥ 22.5).
- Ajout / modification / suppression d'articles par n'importe quel poste du réseau.
- Réglage de la **quantité** (boutons + / − ou saisie directe).
- **Mesure par unité** optionnelle : un nombre + une unité de poids ou de volume
  (mg, cg, g, kg, ml, cl, dl, L). Affichage : *500 g*, *1 L*, ou *2 × 1 L* si quantité > 1.
- **Prix** (€) par article, éditable, affiché **à droite de chaque article** dans la colonne
  principale (avec le sous-total *prix × quantité* si quantité > 1). Le prix **n'apparaît pas**
  par article dans le Markdown : le titre du fichier indique seulement le **montant moyen attendu**
  (`Nom de la liste - Montant moyen auquel s'attendre : 12,30 €`, somme des prix × quantités).
  Le prix se saisit à la main ; il n'est **récupéré par l'import de lien** que sur les sites qui
  l'exposent en clair (ni Delhaize ni Colruyt, voir Scrapers).
- Case « pris » pour cocher les articles au fur et à mesure.
- **Réserve / garde-manger** : mettre un produit à **quantité 0** le garde dans le catalogue
  (pour le réactiver plus tard) mais l'**exclut de la liste de courses** (aperçu et fichier exporté).
  Badge « 🗄️ réserve » sur ces produits ; bouton pour masquer/afficher la réserve.
- **Remise à zéro** : bouton (barre du bas) qui remet toutes les quantités à 0 d'un coup
  — pratique après les courses. Les produits passent en réserve sans être supprimés.
- **Articles cochés affichés automatiquement** : les articles cochés (`- [x]`) dans le fichier
  apparaissent **barrés (☑) dans l'aperçu**, chargés au démarrage et **rafraîchis automatiquement**
  dès que le fichier change (voir « Détection des modifications externes »). Plus besoin de bouton dédié.
- **Retirer les articles pris** : bouton (barre du bas) qui **relit le fichier Markdown**
  (celui synchronisé par Nextcloud) et retire de la liste tous les articles que vous avez
  cochés (`- [x]`) pendant les courses — ils repassent en réserve. Le reste à acheter demeure.
- **Import depuis un lien produit** : collez l'URL d'un article (Delhaize, Colruyt, ou tout site
  exposant les balises Open Graph / JSON-LD) dans la zone d'ajout puis cliquez **Importer** :
  le **nom** et l'**image** du produit sont récupérés (côté serveur) et pré-remplissent le formulaire.
  Si un **magasin** du même nom existe, il est présélectionné. Il reste à régler la quantité et **Ajouter**.
- **Scrapers personnalisés** (bouton 🧲) : par défaut l'import lit les balises **Open Graph** et
  **JSON-LD** (générique, sans configuration). Pour un site précis, ajoutez un scraper : un **domaine**
  (ex. `delhaize.be`) et des **règles** d'extraction du nom et de l'image. Une règle peut être
  `og:title`, `meta:NOM`, `jsonld:Product.name` (chemin pointé, `.last` pour un tableau),
  `breadcrumb:last`, `title`, ou `regex:MOTIF` ; plusieurs essais avec `||`
  (ex. `jsonld:Product.name || og:title`). On peut aussi extraire le **prix** (règle Prix). Un champ
  vide retombe sur le générique. Bouton **Tester** pour vérifier un lien. Un scraper désactivé n'est
  pas utilisé.
  Note sur le prix : **Delhaize** et **Colruyt** n'exposent pas le vrai prix dans la page
  (il est chargé ensuite en JavaScript, propre au magasin) — le prix est donc **à saisir à la main**
  pour ces sites. Le scraping ne récupère le prix que sur les sites qui le publient en JSON-LD
  (`Product.offers.price`) ou en balise meta (`product:price:amount` / `og:price:amount`).
- **Bookmarklet « Ajouter à ma liste »** (dans 🧲 Scrapers) : pour récupérer le **vrai prix** de
  Delhaize/Colruyt, glissez le bouton dans la barre de favoris de votre navigateur. Sur une page
  produit (où votre navigateur affiche le vrai prix), un clic envoie **nom + prix + image** à
  l'appli, qui pré-remplit le formulaire d'ajout (vous vérifiez puis « Ajouter »). Le bouton
  intègre l'adresse de votre appli ; la détection du prix lit le montant affiché sur la page.
- **Import d'image** redimensionnée automatiquement (≤ 500 px, JPEG compressé) côté navigateur.
  **Survol** d'une vignette → aperçu agrandi (cadre max 512×512) qui suit le curseur.
- **Magasins** (bouton 🏪) avec icône, assignables à chaque article.
- **Catégories en arbre** (bouton 📁) : groupes et sous-groupes à profondeur libre
  (ex. *Bières › Bières spéciales › Trappistes*) pour ranger et retrouver les articles.
  La liste est affichée groupée par catégorie (sections repliables) avec une **recherche**.
  Les catégories peuvent être triées **automatiquement (A→Z)** ou **manuellement par glisser-déposer**
  (poignée ⠿ : déposer entre deux lignes = réordonner, sur une ligne = en faire une sous-catégorie).
  On peut leur attribuer une **couleur** (les sous-catégories en héritent) : les sections de la
  liste se colorent (point + bordure). Bouton 🚫 pour retirer la couleur.
  Chaque catégorie peut afficher un **liseré** (contour) sur son texte : une case **Liseré**
  active/désactive le contour, et un sélecteur en choisit la **couleur** (utile pour rester lisible
  avec une couleur claire sur fond blanc).
- Les **listes déroulantes** (magasins, catégories) sont triées **par ordre alphabétique**.
- **Mini-listes** (colonne de gauche 📋) : de petites listes-recettes/presets. Le bouton **➕**
  enregistre la **liste en cours** (produits à quantité > 0) sous un nom demandé sur le moment,
  avec trois choix : **Confirmer** (garde la liste en cours), **Confirmer et effacer** (vide ensuite
  la liste de courses) ou **Annuler**. **Double-cliquez** une mini-liste pour **ajouter** (cumul)
  ses quantités à la liste en cours — ex. *Bolognaise* ajoute 1× HE Bolognaise et 4× passata.
  Chaque mini-liste a des boutons pour l'**écraser** (💾) avec la liste en cours, la **renommer** (✏️),
  ajouter des **notes** (📝, éditeur WYSIWYG à **deux zones** : une *note générale* qui reste dans
  l'appli, et une zone *« à ajouter à la description »* qui, **quand on applique la mini-liste**, est
  ajoutée à la **description de la liste active** — donc au Markdown — si elle n'est pas vide, sans
  doublonner), mettre une **image de fond** (🖼️) ou la **supprimer** (🗑️). Les mini-listes sont
  **réordonnables** par glisser-déposer (poignée ⠿). Contrairement aux *Listes enregistrées* (🔖) qui **remplacent** les
  quantités, les mini-listes les **additionnent**.
- **Listes enregistrées** (bouton 🔖) : enregistrez les quantités actuelles sous un nom
  (ex. « Semaine type », « BBQ ») et **rechargez-les** plus tard. Charger une liste remplace
  les quantités en cours ; les produits restent dans le catalogue. Possibilité d'écraser/supprimer.
  Chaque liste peut aussi recevoir une **couleur principale** : quand la liste est active, l'interface
  se recolore (dégradé de l'en-tête, boutons) à partir de cette couleur. Bouton 🚫 pour revenir au vert.
  Chaque liste peut avoir une **description** : bouton 📝 à côté du nom (en haut à gauche) → éditeur
  **WYSIWYG** (gras, italique, titres, listes, liens) à **deux zones** : une **description principale**
  (conservée) et des **compléments** alimentés par les mini-listes et **effacés à la remise à zéro**.
  Les deux sont enregistrées en **Markdown**, placées **en haut** du fichier généré (sous le titre) et
  dans l'aperçu.
  Chaque liste peut pointer vers **son propre fichier Markdown** : la liste **chargée** devient
  « active » et c'est son fichier qui est utilisé pour Sauver / Retirer les pris
  (sinon le fichier par défaut de ⚙️ Paramètres). Le titre du `.md` reprend le nom de la liste.
  **Quand une liste est active, toute modification (ajout, suppression, quantité, remise à zéro,
  retrait des pris) est enregistrée automatiquement** dans cette liste — pas besoin de « écraser ».
- **Filtre par magasin** et **recherche** dans la barre d'outils de la liste.
- **Deux vues** (bouton 📂 / ↕️) : *Par catégorie* (groupée, repliable, articles triés A→Z) ou *À plat*.
  En vue à plat, un menu de tri : **manuel** (glisser-déposer par la poignée ⠿ pour l'ordre du fichier),
  **nom (A→Z)**, **magasin** ou **catégorie**.
- **Aperçu Markdown en direct** dans un panneau de droite **redimensionnable** (glisser la poignée ;
  bouton 👁️ pour le masquer). La liste finale reste **plate, par produit**.
- **Export Markdown** vers un dossier Nextcloud local, avec les images dans un sous-dossier `images/`.
- Synchronisation automatique entre postes (rafraîchissement toutes les 5 s).
- **Détection des modifications externes du fichier** : l'appli surveille la date de modification
  du `.md` (toutes les 8 s ; via WebDAV si activé, sinon en local). Si tu coches des articles depuis
  ton téléphone (app Notes), l'appli **recharge automatiquement** les « pris » et rafraîchit l'aperçu.

## Démarrage

1. Double-cliquez sur **`Demarrer-serveur.bat`** (ou lancez `node server.js` dans un terminal).
2. Le terminal affiche les adresses d'accès, par ex. :
   ```
   Local   : http://localhost:8080
   Réseau  : http://192.168.1.20:8080
   ```
3. Sur les autres ordinateurs du réseau, ouvrez l'adresse `Réseau` dans un navigateur.

> ⚠️ Au premier accès réseau, le **pare-feu Windows** peut demander une autorisation
> pour Node.js : cliquez sur « Autoriser l'accès » (réseaux privés).

## Configuration de l'export Nextcloud

1. Cliquez sur l'icône ⚙️ en haut à droite.
2. Renseignez le **dossier d'export** : un chemin local **sur l'ordinateur qui exécute le serveur**,
   typiquement votre dossier synchronisé Nextcloud, par ex. :
   ```
   C:\Users\Marc\Nextcloud\Courses
   ```
3. Enregistrez, puis cliquez sur **💾 Sauver vers Nextcloud**.

Le titre de la liste n'est plus réglable dans les paramètres : c'est toujours le nom de la
**liste enregistrée active** (🔖). Sans liste active, le titre par défaut est « Liste de courses ».

Le serveur écrit alors dans ce dossier :

```
Courses/
├── Liste de courses.md     <- le fichier Markdown
└── images/                 <- les images référencées par le .md
    ├── xxxxxxxx.jpg
    └── ...
```

Nextcloud synchronise ensuite le tout vers le cloud.

### Lecture/écriture directe via WebDAV (recommandé si vous éditez aussi le `.md` ailleurs)

Si vous modifiez la liste sur un autre appareil (ex. l'app **Notes** sur Android), la copie locale
synchronisée peut être **en retard** sur le cloud (surtout avec les « fichiers à la demande »).
Dans ⚙️ Paramètres, section **WebDAV (Nextcloud)** :

1. Cochez **« Lire / écrire le `.md` directement dans Nextcloud »**.
2. **URL WebDAV** : `https://VOTRE-CLOUD/remote.php/dav/files/UTILISATEUR/`
3. **Identifiant** + **mot de passe d'application** (à créer dans Nextcloud → Paramètres → Sécurité).
4. **Tester la connexion**, puis Enregistrer.

L'appli lit alors les **articles cochés** (et **« Retirer les pris »**) et écrit **« Sauver »** directement
dans le cloud (toujours la version à jour, sans dépendre de la synchro locale). Les chemins
d'export configurés sont interprétés comme des chemins **dans Nextcloud** (la partie après
« Nextcloud/ », ex. `Notes/Courses.md`).

## Format du Markdown généré

```markdown
# Liste de courses

_Mis à jour le 04/06/2026 18:30:00_

- [ ] **Pommes** — Quantité : 3 — 🏪 Carrefour
  ![Pommes](images/8f3a....jpg)
- [x] **Lait** — Quantité : 2
```

Le fichier final est **organisé par magasin** (une section `##` par enseigne),
plus une section « Sans magasin ». L'ordre des magasins suit leur ordre de création ;
l'ordre des articles dans chaque section suit l'ordre de la liste (glisser-déposer).
Les images ne sont **pas** incluses dans le Markdown.

```markdown
## 🏪 Colruyt

- [ ] **Lait** — 2 × 1 L
- [ ] **Pâtes** — Quantité : 1
```

> Les **catégories** servent à organiser/retrouver les articles dans l'application ;
> elles n'apparaissent pas dans le fichier final, qui est classé par magasin.

## Détails techniques

- `server.js` — serveur HTTP + API REST + base SQLite (`data/courses.db`).
- `public/` — interface (HTML / CSS / JS), aucune librairie externe.
- `data/images/` — images stockées par le serveur.
- `data/config.json` — chemin d'export et titre.
- Port par défaut : **8080** (modifiable via la variable d'environnement `PORT`).
