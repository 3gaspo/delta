# Delta

Delta permet de suivre ses finances personnelles : comptes, opérations, récurrences et statistiques. L’application propose un mode local et un mode Firebase pour retrouver ses données avec un compte utilisateur.

Le nom affiché dans l’application, les favoris et les métadonnées d’installation web est **Delta** ; le nom technique npm est `delta`. Le manifeste est dans `public/manifest.json`, l’icône de l’application dans `public/delta.svg` et le logo des paramètres dans `public/gaspo_logo.svg`.

Les icônes utilisent un canevas de 512 × 512, un fond noir opaque et des formes gris-blanc `#D9D9D9`. Les PNG `public/delta-192.png` et `delta-512.png` sont les exports standard ; `delta-maskable-512.png` (Android) et `delta-apple-touch-icon.png` (Apple, 180 × 180) appliquent la même marge de 10 % par côté, avec un symbole à 80 % de sa taille d’origine. Ils dérivent du SVG et sont référencés par le manifeste et les métadonnées Apple. Après modification du SVG, régénérer ces exports.

## Fonctionnalités

- Comptes courants et comptes de dette, soldes initiaux, archivage, ordre et partage des dépenses. Cash et Dettes sont créés à zéro au premier lancement ; les profils existants reçoivent ces comptes une seule fois s’ils manquent. Un solde de dette positif représente une créance, un solde négatif une somme due.
- Dépenses, revenus, virements, opérations groupées, statuts en attente ou masqués, catégories colorées et tags. Les dépenses groupées ont un seul compte payeur, ou External, et se répartissent par montants ou ratios avec un total vérifié au centime. Chaque part est liée à un compte de dette et orientée For me / For others ; seules les parts personnelles entrent dans les statistiques. Les parts personnelles payées par External suivent le filtre des dettes.
- Règles récurrentes, abonnements, prévisions de trésorerie et alertes ; choix de conserver ou supprimer l’historique lors de la suppression d’une règle.
- Historique avec recherche et filtres, statistiques de soldes, flux financiers et répartition par catégorie.
- Export CSV et choix de la devise d’affichage : EUR, USD, JPY ou GBP.
- Import assisté CIC et BoursoBank via un userscript, avec aperçu, détection de doublons et validation avant enregistrement.
- Thèmes clair et sombre persistants et interface adaptée aux petits écrans.

## Écrans

| URL | Écran |
| --- | --- |
| `/home` | Home : historique, recherche, filtres et ajout d’opération |
| `/accounts` | Accounts : comptes, récurrences et prévisions |
| `/stats` | Statistics |
| `/settings` | Settings : catégories, tags, devise, thème, compte et export |
| `/import` | Aperçu et validation d’un import bancaire |

Dans Settings, les volets `Categories` et `Tags` sont fermés par défaut. Ouvrez le volet voulu pour afficher la liste complète et ses commandes de gestion.

La racine `/` redirige vers l’accueil. La connexion s’affiche lorsqu’aucune session n’est active. Les écrans secondaires sont chargés à la demande.

Un tutoriel présente le but de l’app, puis les fonctions principales de ses quatre onglets avec leurs icônes. Il s’ouvre à la première visite de l’accueil après connexion et sa fermeture est mémorisée pour ce compte dans le navigateur. La section Help de Settings regroupe `View tutorial` et `Detailed functionalities`, qui ouvre un guide des parcours et des calculs de l’app.

## Prévisions mensuelles

Dans Accounts, le plan mensuel ramène les récurrences actives à un mois (avec la part personnelle des comptes partagés). Pour chaque catégorie budgétée, il retient le plus élevé du budget et des récurrences de cette catégorie ; les récurrences sans budget s’ajoutent. La différence revenus moins dépenses donne le flux mensuel prévu. Le patrimoine affiché avec « Monthly Plan » est le patrimoine actuel augmenté de ce flux.

Ce calcul représente un mois type, et non le reste du mois recalculé à partir des dépenses déjà réalisées. Les alertes de trésorerie constituent un calcul distinct : elles simulent les opérations futures et les récurrences des 60 prochains jours, sans ajouter les budgets.

Les anciennes dettes payable sont lues avec un solde signé ; leurs écritures historiques gardent leur valeur économique. Les heures restent masquées dans l’historique. Les saisies manuelles conservent l’heure de création sur la date locale choisie pour ordonner les opérations ; une édition conserve l’heure existante. Les récurrences sont générées à minuit local du jour prévu, y compris lors des changements d’heure.

## Stack et organisation

React 19, TypeScript 5.8, Vite 6, Tailwind CSS 4, React Router, Lucide et Firebase Authentication / Firestore, avec Recharts pour les graphiques.

- [src/pages/](src/pages/) : écrans de l’application.
- [src/providers/](src/providers/) : authentification, données et thème.
- [src/components/accounts/](src/components/accounts/) et [src/components/transactions/](src/components/transactions/) : formulaires et présentation des comptes et opérations.
- [src/utils/](src/utils/) : calculs financiers, flux et récurrences.
- [src/lib/bankImport.ts](src/lib/bankImport.ts) : validation et identification des lignes importées.
- [scripts/](scripts/) et [tests/](tests/) : construction du userscript et tests de l’import et des calculs.
- [src/styles/](src/styles/) : imports des styles partagés et styles propres à l’application.

## Installation

Environnement de référence : Node.js 24 et npm. Exécuter les commandes depuis ce dépôt.

```bash
npm ci
npm run dev
```

Le serveur de développement écoute sur le port 3000. Ouvrir `http://localhost:3000`.

## Configuration et données

Sans configuration Firebase complète, Delta utilise le stockage local du navigateur et crée une session de développement au premier lancement.

Le mode local conserve ses données dans le `localStorage` du navigateur, sans synchronisation entre appareils. Sa session de développement n’est pas une authentification distante. Changer de mode de stockage ne transfère pas automatiquement ces données.

Avec Firebase, `Forgot password?` envoie un lien de réinitialisation à l’adresse saisie. Le formulaire indique qu’une adresse est inconnue si Firebase le signale. Lorsque Firebase protège l’existence des comptes, l’accusé de réception reste générique.

`Continue as guest` ouvre une session de test sans compte. Les données et réglages invités restent dans le `sessionStorage` de l’onglet, sans écriture dans Firestore. Ils sont conservés au rechargement et effacés à la fermeture de l’onglet ou après confirmation avec `End guest session` dans Settings.

Pour utiliser Firebase, copier [.env.example](.env.example) vers `.env.local` et renseigner la configuration de l’application web :

```dotenv
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
```

Activer l’authentification email/mot de passe et Firestore dans le projet Firebase concerné. Ces variables sont lues par Vite au démarrage et lors du build : redémarrer le serveur ou reconstruire après une modification. Conserver les fichiers d’environnement locaux hors Git.

Dans Firebase Console → Authentication → Templates → Password reset, renseigner `Delta` dans le champ `Sender name`. [Paramètres du modèle Firebase](https://docs.cloud.google.com/identity-platform/docs/reference/rest/v2/Config#EmailTemplate)

## Commandes et validation

| Commande | Rôle |
| --- | --- |
| `npm ci` | Installer les versions du lockfile, y compris l’archive UI locale |
| `npm run dev` | Lancer le serveur de développement sur le port 3000 |
| `npm run lint` | Vérifier les types avec `tsc --noEmit` |
| `npm run check:ui` | Vérifier l’archive UI, son empreinte, le lockfile et les réexports |
| `npm run build` | Exécuter `prebuild` puis générer le site statique dans `dist/` |
| `npm run preview` | Prévisualiser le dernier build localement |

`npm run test:bank-import` couvre l’extraction et la validation des imports ainsi que la détection des doublons.

## Import bancaire

Installer [public/delta-bank-import.user.js](public/delta-bank-import.user.js) dans un gestionnaire de userscripts compatible avec les API `GM_*`. Sur une page d’opérations CIC ou BoursoBank prise en charge, charger les opérations souhaitées puis utiliser **Import transactions**. Delta ouvre un brouillon : choisir le compte, vérifier les lignes et valider leur enregistrement.

Le script lit les opérations déjà chargées dans la page bancaire. L’import est limité aux opérations en EUR ; il ne constitue pas une connexion bancaire automatique. Le transfert temporaire du brouillon expire après 30 minutes.

La destination actuelle est `https://delta-d85d8.web.app`, avec une option de développement vers `http://localhost:3000` dans le menu du userscript. Un autre domaine nécessite d’adapter les URL autorisées et la destination dans les sources du script.

Après modification de [scripts/bank-extractors.mjs](scripts/bank-extractors.mjs), [scripts/userscript-runtime.js](scripts/userscript-runtime.js) ou de l’en-tête du script :

```bash
npm run build:userscript
npm run test:bank-import
```

Les tests financiers se lancent avec `node --import tsx --test tests/financial.test.ts`. Le test navigateur [tests/bank-import.browser.mjs](tests/bank-import.browser.mjs) nécessite Chrome, Playwright et Delta en mode local sur le port 3000 ; ses prérequis sont indiqués en tête du fichier.

## Chargement et données initiales

Un échec de lecture affiche un message bref avec la commande `Reload page`, sans présenter une fausse liste vide. Le rechargement relance la lecture des données existantes. Les échecs d'enregistrement conservent leurs messages et parcours de nouvelle tentative dans le formulaire ou l'action concernés.

Les catégories et tags par défaut sont ajoutés au premier lancement du compte. Une suppression reste enregistrée en local et dans Firebase, sans réinsertion automatique à la connexion suivante. Les catégories réelles sont supprimables ; leurs opérations et récurrences restent conservées sans catégorie. Uncategorized est un regroupement virtuel, affiché seulement si des entrées y sont rattachées, sans commande de gestion. Les anciennes références sont conservées en stockage et interprétées comme sans catégorie dans les vues. Les formulaires restent utilisables quand la liste est vide. Une réinitialisation complète explicite restaure les valeurs initiales.

Les récurrences génèrent toutes les échéances dues depuis leur date initiale jusqu'à la fin du jour courant, sans plafond total de 500. Les écritures Firebase sont fractionnées en lots techniques, sans tronquer le rattrapage ; leurs identifiants stables permettent de reprendre après un échec sans doublon.

Après un report du départ d’une récurrence, les écritures existantes restent dans l’historique. La nouvelle date de départ fixe le début des écritures à générer, de la prochaine échéance affichée et de la projection.

## Interface partagée

L’application utilise `@3gaspo/app-ui`, actuellement en version 0.1.23, pour la navigation, les titres, dialogues, formulaires, commandes, retours d’état et formats visibles. Inter et Source Sans 3 sont hébergées avec l’application. Source Sans 3 sert au titre portant le nom de l’app, et Inter au reste de l’interface. Les dates affichées utilisent `en-GB` et les heures le format 24 h ; les formats de stockage et d’export restent propres à l’application.

L’archive est incluse dans [vendor/](vendor/) et référencée par `package.json` et `package-lock.json`. Ce dépôt est installable et déployable seul : aucun accès au dépôt source voisin `app-ui` ni à un registre privé n’est nécessaire. Relancer `npm ci` après un pull qui change les dépendances. La vérification du package partagé s’exécute automatiquement avant le build.

## Déploiement

Le site statique est servi par Firebase Hosting depuis `dist/`. [firebase.json](firebase.json) redirige les routes de l’application vers `index.html` et déclare aussi les règles et index Firestore.

Après avoir authentifié la CLI Firebase et sélectionné le bon projet :

```bash
git pull
npm ci
npm run build
firebase deploy --only hosting
```

Ajouter `--project ID_DU_PROJET` si aucun projet n’est sélectionné. Un `firebase deploy` sans restriction peut aussi publier les règles et index Firestore déclarés. Un retour à une version conservée dans l’historique Firebase Hosting restaure le site, pas les données.
