# EstimImmo Android (Expo Go)

Version mobile autonome d'EstimImmo. L'application interroge directement les API
publiques.

## Dépôt GitHub et installation

```bash
git clone https://github.com/ppisback1980-prog/AppEstimImmo.git
cd AppEstimImmo
npm install
```

Aucune clé API ni secret n'est nécessaire : l'application interroge uniquement des API
publiques. L'identifiant du projet EAS (`extra.eas.projectId`) est public et peut être
versionné.

## Lancement sur le téléphone

Prérequis : Node.js, l'application **Expo Go** installée sur le téléphone, et le PC et
le téléphone sur le même réseau Wi-Fi.

```bash
npm install
npx expo start
```

Ouvrez **Expo Go** sur le téléphone et scannez le QR code affiché dans le terminal.
L'exécution se fait dans Expo Go : aucun Android Studio, JDK ni SDK n'est nécessaire.

## Fonctionnement

- **Adresse** : autocomplétion et géocodage via l'API Adresse
  (`api-adresse.data.gouv.fr`).
- **Comparables** : API tabulaire data.gouv.fr, ressource DVF `2026s1`
  (`rid = 4fa87df4-ac08-447f-8460-2daed16c2cfb`). La rue est recherchée en premier,
  puis le périmètre s'étend à 1, 2 et 10 km avec un filtre géographique côté API et un
  calcul de distance haversine côté téléphone.
- **Calcul** : transcription TypeScript du moteur PHP (`estimation_model.php`),
  pondération récence/proximité, fourchette P10/P90, bonus garage (+3 %) et jardin
  (+0,08 %/m², plafonné à +4 %), catégorie neuf/ancien sans effet sur le montant.
- **Historique** : conservé uniquement sur le téléphone (AsyncStorage), 30 dernières
  estimations. Aucun login, aucun mot de passe.
- **Cache** : les réponses API sont mises en cache temporairement (24 h pour le DVF,
  30 jours pour le géocodage). Ce n'est pas un jeu de données embarqué.

En cas d'indisponibilité de l'API, l'application affiche un message explicite : il n'y a
pas de repli sur une base locale, conformément au choix « API uniquement ».

## Structure

```text
src/app/           écrans (accueil, formulaire, résultat, historique) — Expo Router
src/api/           géocodage et client API tabulaire DVF
src/engine/        moteur d'estimation, géométrie et validation
src/components/    carte Leaflet (WebView) et composants d'interface
src/context/       résultat partagé entre les écrans
src/storage/       cache API et historique local
__tests__/         tests unitaires du moteur
```

## Vérification

```bash
npx tsc --noEmit      # typage
npx expo lint         # lint
npm test              # tests du moteur
npx expo-doctor       # diagnostic des dépendances
npx expo export --platform android  # bundle sans SDK Android
```

## Limites

- Une seule ressource DVF semestrielle est utilisée : moins de comparables que la base
  locale du site web.
- La carte et les estimations nécessitent une connexion Internet.
- Expo Go exécute le code JavaScript : pour distribuer un APK autonome, utilisez EAS
  Build. Le profil `preview` de `eas.json` produit un APK installable directement
  (distribution interne, sans Play Store) :

```bash
npm install -g eas-cli
eas login
eas build --platform android --profile preview
```

Le suivi du build se fait avec `eas build:list --limit 1`. Le premier build génère une
keystore conservée par Expo ; elle sera réutilisée pour les mises à jour.
"# AppEstimImmo" 
