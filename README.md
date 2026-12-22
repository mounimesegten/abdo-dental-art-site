# Site Abdo Dental Art

Site vitrine statique du laboratoire **Abdo Dental Art** (Sala Al Jadida, Salé), destiné aux
chirurgiens-dentistes. Trois langues : **français** (par défaut), **arabe**, **anglais**.
Aucune dépendance externe : pas de police Google, pas de CDN, pas de script tiers, pas de
formulaire, pas de cookie. Rien à installer côté serveur.

## Contenu du dossier

```
index.html              version française (langue par défaut)
ar/index.html           version arabe (dir="rtl", police Cairo)
en/index.html           version anglaise
assets/style.css        feuille de style unique (commune aux trois langues)
assets/lockup-dark.svg  logo complet (marque + nom), version crème : en-tête sur ordinateur
assets/logo-mark-dark.svg   marque seule, version crème : en-tête sur téléphone, pied de page, carte
assets/logo.svg         marque bleue #1B3A6B : favicon (SVG)
assets/favicon-32.png   favicon 32 px, pour les navigateurs qui n'affichent pas le SVG
assets/logo-512.png     favicon PNG 512 px (écran d'accueil, partage)
assets/logo-180.png     icône d'écran d'accueil iOS
assets/lockup-v1.svg    variante 1 du logo, non utilisée (conservée au cas où le laboratoire la préfère)
assets/fonts/cairo-*.woff2   police Cairo, hébergée localement (SIL Open Font License)
apercu-fr-desktop.png   aperçu pleine page, français
apercu-ar-desktop.png   aperçu pleine page, arabe
apercu-en-desktop.png   aperçu pleine page, anglais
apercu-fr-mobile.png    aperçu téléphone (français)
apercu-ar-mobile.png    aperçu téléphone (arabe)
```

Le site n'affiche **aucun prix** : c'est un choix du laboratoire. Les tarifs sont envoyés au
praticien qui les demande. Les prix sont tout de même présents dans les sources (`content_*.py`,
champ `price` de chaque ligne) : passer `SHOW_PRICES` à `True` dans `build.py` les affiche dans
la section Services, sans autre modification.

## Adresses et changement de langue

| Langue | Adresse |
| --- | --- |
| Français | `/` |
| Arabe | `/ar/` |
| Anglais | `/en/` |

Le sélecteur de langue (FR · AR · EN) est visible en haut de page sur ordinateur, et dans le
menu burger sur téléphone. Chaque page déclare ses versions `hreflang` et une adresse
`canonical`.

**À faire après l'achat du domaine :** les balises `hreflang` et `canonical` utilisent
aujourd'hui l'adresse provisoire `https://abdodentalart.com`. Remplacer cette adresse par le
domaine définitif dans les trois fichiers `index.html` (rechercher `abdodentalart.com`).

## Mettre le site en ligne

### Option 1 — hébergement classique (cPanel, Hostoweb, OVH…)

1. Se connecter au panneau de l'hébergeur (cPanel).
2. Ouvrir le **Gestionnaire de fichiers**, puis le dossier `public_html`.
3. Supprimer la page d'attente éventuelle, puis envoyer `index.html`, le dossier `ar/`,
   le dossier `en/` et le dossier `assets/` (ou envoyer l'archive `abdo-dental-art-site.zip`
   puis « Extraire »).
4. Le site est en ligne dès que le domaine pointe sur l'hébergement.

Aucune base de données, aucun PHP, aucun réglage à faire.

### Option 2 — hébergement gratuit (le plus rapide pour montrer le site)

- **Netlify Drop** : https://app.netlify.com/drop — glisser le dossier `abdo-dental-art-site`,
  le site est en ligne en quelques secondes sur une adresse temporaire (`xxx.netlify.app`),
  avec les trois langues.
- **GitHub Pages** : envoyer les fichiers dans un dépôt, activer Pages dans les réglages.

## Modifier le contenu

Chaque page contient tout son texte, en clair, dans son `index.html`. Les endroits à connaître :

| Élément | Où chercher |
| --- | --- |
| Nom, adresse, téléphone, email | carte « fiche laboratoire », section `contact`, pied de page |
| Numéro WhatsApp | `https://wa.me/212661398222` (liens) et `+212 661 398 222` (texte affiché) |
| Prothèse amovible (liste du tarif) | section `id="services"` |
| Gouttières d'alignement | section `id="aligners"` |
| Logo | `assets/lockup-dark.svg` (en-tête, ordinateur), `assets/logo-mark-dark.svg` (téléphone, pied de page), `assets/logo.svg` (favicon) |
| Textes de présentation | sections `id="lab"` et `id="trial"` |

Les trois langues doivent rester cohérentes : si un texte change en français, il faut le
changer aussi dans `ar/index.html` et `en/index.html`.


Les sources du site (textes des trois langues dans `content_fr.py`, `content_en.py`,
`content_ar.py`, et le gabarit `build.py`) sont conservées hors du dossier du site ; elles
permettent de régénérer les trois pages d'un coup :

```
python3 build.py
```

## À compléter plus tard

- **Photos de réalisations** : des photos sont en place pour TCS, prothèse fixe, prothèse
  résine et stellite métallique. Les sections ODF et gouttières d'alignement ont un emplacement
  réservé, à remplir avec des photos au format 3:2 (1500 × 1000 px), JPG, 300 Ko maximum,
  sans patient identifiable ni filigrane d'un autre laboratoire.
- **Horaires** : non indiqués pour le moment.
- **Nom de domaine** : le site fonctionne tel quel avec n'importe quel domaine.
- **Page tarifs** : retirée à la demande du laboratoire ; elle peut être rajoutée plus tard.

## Contenu des sections de service

Chaque section de service n'affiche que le titre de la catégorie, les photos et le bouton
« Demander un devis ». La phrase de présentation, le titre « Spécifications » et la liste des
prestations ne sont plus affichés : ce sont les détails que le laboratoire donne à la personne
qui demande un prix, et ils partent dans le devis.

Ces textes sont conservés dans `build/content_fr.py`, `content_en.py` et `content_ar.py` (clés
`intro`, `items`, `note`). Pour les réafficher, passer `SHOW_SERVICE_DETAILS = True` dans
`build.py` puis relancer `python3 build.py`. Rien n'a été supprimé.

## Points de conformité

- Le site s'adresse aux chirurgiens-dentistes, pas au public : le laboratoire ne reçoit pas de
  patients, et aucune publicité vers les patients n'y figure.
- Aucun prix n'est affiché, dans aucune langue.
- Aucune donnée n'est collectée : pas de formulaire, pas de cookie, pas de statistiques.
- Les numéros de téléphone et les adresses email restent en chiffres et caractères latins,
  y compris sur la page arabe.

## Vérifié

- Rendu contrôlé dans Chrome : ordinateur 1440 px et téléphone 390 px, pour les trois langues.
- En-tête bleu marine (#1B3A6B) avec le logo crème : le logo complet sur ordinateur, la marque
  seule avec le nom en texte sur téléphone. Favicon vérifié en SVG et en PNG.
- Page arabe en `dir="rtl"` : la mise en page est bien inversée, la police Cairo s'applique au
  texte arabe, et les numéros restent lisibles de gauche à droite.
- Tous les liens sont internes (`#ancre`), `tel:`, `mailto:`, `wa.me`, ou une recherche
  Google Maps. Aucun lien externe cassé.
