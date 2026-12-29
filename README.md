# Portfolio ASTOU. · Guide de mise en ligne

Ce dossier contient votre site complet :

| Élément | Où | Rôle |
| --- | --- | --- |
| Le site | `index.html` | La page d'accueil et les fiches projets (adresses `#projet-…`) |
| Vos projets | `content/projets.json` | Modifiés depuis l'espace d'administration |
| Vos infos | `content/site.json` | E-mail, LinkedIn, photo, CV, parcours, compétences |
| L'administration | `admin/` | L'espace pour ajouter vos projets, à l'adresse `/admin` |
| Vos images | `images/` | Photo, et `images/uploads/` pour les images ajoutées depuis l'admin |
| Votre CV | `files/cv.pdf` | Remplaçable depuis l'admin |
| Pages annexes | `404.html`, `merci.html` | Page introuvable, confirmation d'envoi |
| Réglages Netlify | `netlify.toml` | Aucun « build » : le site est publié tel quel |

Fonctionnement : quand vous enregistrez un projet dans `/admin`, il est enregistré dans votre dépôt GitHub. Netlify voit le changement et remet le site à jour en environ une minute. Les messages du formulaire de contact arrivent dans Netlify et dans votre boîte mail.

Tout est gratuit : GitHub (gratuit), Netlify (offre gratuite), Sveltia CMS (gratuit, open source). Seul un nom de domaine personnalisé est payant (étape 8, facultative).

---

## Étape 1 · Créer votre dépôt GitHub (10 min)

1. Créez un compte sur github.com.
2. Cliquez sur **New repository**. Nom : `portfolio`. Choisissez **Public** ou **Private**, puis **Create repository**.
3. Décompressez le fichier zip sur votre ordinateur.
4. Dans le dépôt, cliquez sur **uploading an existing file**, puis glissez **le contenu** du dossier (pas le dossier lui-même) : `index.html`, `admin`, `content`, `files`, `images`, etc. Cliquez sur **Commit changes**.

## Étape 2 · Indiquer votre dépôt à l'administration

Déjà fait : `admin/config.yml` pointe vers `Astou244/monportfolio`.

## Étape 3 · Mettre le site en ligne sur Netlify (10 min)

1. Créez un compte sur netlify.com avec **Sign up with GitHub**.
2. **Add new project → Import an existing project → GitHub**, choisissez `monportfolio`.
3. Laissez **Build command** vide et **Publish directory** sur `.` (un point). Cliquez sur **Deploy**.
4. Dans **Project configuration → Change project name**, choisissez un nom, par exemple `astou-portfolio`. Votre site sera à l'adresse `https://astou-portfolio.netlify.app`.

## Étape 4 · Activer le formulaire de contact (5 min)

1. Dans Netlify, ouvrez **Forms** et activez la détection des formulaires (**Enable form detection**) si Netlify le demande.
2. Relancez une publication : **Deploys → Trigger deploy → Deploy site**.
3. Le formulaire `contact` apparaît dans **Forms**.
4. Pour recevoir un e-mail à chaque message : **Forms → Form notifications → Add notification → Email notification**, puis votre adresse e-mail. Utilisez l'adresse de votre compte Netlify : c'est la plus simple.
5. Testez : envoyez-vous un message depuis votre site.

Les messages restent aussi consultables dans l'onglet **Forms** de Netlify. Le formulaire contient un piège anti-robots invisible.

## Étape 5 · Créer votre clé d'accès à l'administration (5 min)

1. Sur GitHub : votre photo → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Nom : `Portfolio admin`. Expiration : 1 an.
3. **Repository access → Only select repositories →** `monportfolio`.
4. **Permissions → Repository permissions → Contents : Read and write.**
5. Cliquez sur **Generate token** et copiez la clé (elle ne s'affiche qu'une fois).

Ne partagez jamais cette clé. Si vous la perdez, supprimez-la et créez-en une nouvelle.

## Étape 6 · Utiliser l'administration

1. Allez sur `https://votre-site.netlify.app/admin`.
2. Cliquez sur **Sign in with Token** (connexion avec une clé) et collez votre clé.
3. **Projets → Mes projets** : ajoutez, modifiez, réordonnez ou supprimez vos projets. Pour chaque projet : titre, adresse de la page, catégories, couleur, image, chiffres clés, sections de la fiche et galerie de réalisations.
4. **Mes informations** : e-mail, lien LinkedIn, photo, CV en PDF, formation, expériences, compétences.
5. Cliquez sur **Save** (enregistrer). Le site se met à jour en une minute environ.

Conseils :
- **Adresse de la page** : en minuscules, avec des tirets, par exemple `nafa-invest`. La fiche sera à `…/#projet-nafa-invest`.
- **Images** : JPG ou WebP, environ 1600 px de large et moins de 500 Ko. Le site reste rapide.
- **Chiffres clés** : uniquement des chiffres que vous pouvez justifier, avec leur source ou leur période.
- **Documents confidentiels** : montrez votre démarche et des visuels recréés, avec la mention « Visuel recréé pour le portfolio, données fictives ».

## Écrire un article de blog

Dans `/admin`, ouvrez **Blog → Mes articles → Ajouter un article** : titre, adresse de la page, date, catégorie, résumé, image de couverture et le texte de l'article, avec titres, listes, liens, images et citations. Décochez **Publié** pour garder un brouillon. L'article sera à l'adresse `…/#article-mon-article`.

## Mettre à jour votre CV

Dans `/admin`, ouvrez **Mes informations**, puis le champ **CV en PDF**. Déposez la nouvelle version, puis cliquez sur **Save**. Les boutons « Télécharger mon CV » utilisent aussitôt le nouveau fichier.

## Étape 7 · Remplacer les éléments provisoires

- Ajoutez votre lien LinkedIn dans **Mes informations**.
- Vérifiez les dates de vos expériences.
- Complétez NAFA INVEST et Autoroute de l'Avenir (rôle, période, outils, visuels).
- Ajoutez vos vrais visuels dans chaque projet (champ **Image** et **Réalisations**).

## Étape 8 (facultative) · Un nom de domaine à vous

Achetez un domaine, par exemple `astoucisse.fr` (environ 10 € par an chez OVH, Gandi ou directement chez Netlify), puis dans Netlify : **Domain management → Add a domain**. Netlify fournit le HTTPS gratuitement.

---

## Pour un développeur

- HTML, CSS et JavaScript sans framework ni étape de build. Les données sont dans `content/*.json`, chargées au démarrage.
- Routage par ancre : `#accueil`, `#apropos`, `#projets`, `#competences`, `#contact`, `#projet-<slug>`. Une ancre inconnue affiche la vue 404 ; une URL inconnue affiche `404.html`.
- Formulaire : Netlify Forms (`data-netlify`, `netlify-honeypot`), envoyé en `fetch` encodé en URL avec repli sur `merci.html` sans JavaScript.
- CMS : Sveltia CMS (compatible avec la configuration Decap CMS), back-end GitHub, connexion par clé d'accès.
- Pour ajouter une illustration de secours, complétez l'objet `V` dans `index.html` et l'option correspondante dans `admin/config.yml`.


## Galeries, vidéos, liens et documents dans un projet

Dans /admin, ouvrez « Projets », puis le projet à modifier. En bas de la fiche :

- **Galeries d'images** : créez une galerie par thème (ex. « Posts LinkedIn », « Salon SIPEN »), donnez-lui un titre et ajoutez vos images avec une légende. Sur le site, un clic sur une image l'agrandit, et les flèches permettent de passer à la suivante.
- **Vidéos** : collez un lien YouTube, Vimeo ou Google Drive. La vidéo s'affiche directement dans la page. Pour Google Drive, le fichier doit être partagé en « Tous les utilisateurs disposant du lien ».
- **Liens** : posts LinkedIn ou Instagram, dossier Google Drive, site, article… Choisissez le type, il fixe la petite icône.
- **Documents** : déposez un PDF (plaquette, présentation). Il sera téléchargeable depuis la page.

Pensez à vérifier qu'un document ou un dossier Drive ne contient rien de confidentiel avant de le partager.
