
**Quand :** dès le début du développement du front, idéalement avant de coder la majorité des pages.
💡Tout le module  peut être fait côté front avec **i18next** et **localStorage**, sans toucher le back, puisque les seules données dynamiques (scores, login des amis, nombre d'amis) n’ont pas besoin de traduction.
# 1️⃣ SET UP

Choisir une **librairie  pour React :
-react-i18next - - → très répandu et compatible SSR.
📦 Installer les dépendances :
```bash
  npm install i18next react-i18next i18next-http-backend i18next-browser languagedetector
  ```
⚙️ Créer les fichiers de traduction :
  ```
  /locales
  /en/translation.json
  /fr/translation.json
  /es/translation.json
  ```
📝 Ajouter les traductions pour tous les textes statiques :
a remplir au fur et mesure quon rajoute des mots cles
- Menus : `Home`, `Leaderboard`, `Settings`
- Boutons : `Play`, `Login`, `Logout`
- Messages statiques : `Loading...`, `No matches found`
exemple :
fichier en/translation.json
```json
{
  "welcome": "Welcome to Transcendance!",
  "home": "Home",
  "leaderboard": "Leaderboard",
  "profile": "Profile",
  "settings": "Settings",
  "play": "Play",
  "login": "Login",
  "logout": "Logout",
  "loading": "Loading...",
  "no_matches_found": "No matches found",
  "score": "Score",
  "level": "Level"
}
```
fichierf fr/translation.json
```json
{
  "welcome": "Bienvenue sur Transcendance !",
  "home": "Accueil",
  "leaderboard": "Classement",
  "profile": "Profil",
  "settings": "Paramètres",
  "play": "Jouer",
  "login": "Connexion",
  "logout": "Déconnexion",
  "loading": "Chargement...",
  "no_matches_found": "Aucune partie trouvée",
  "score": "Score",
  "level": "Niveau"
}
```
### 
**2️⃣  CHOISIR LA LANGUE ET IMPORTER LES FICHIERS DE TRADUCTIONS

```ts
import i18n from 'i18next'; // Import du moteur principal i18next
import { initReactI18next } from 'react-i18next'; // Import de l'adaptateur React pour utiliser useTranslation

i18n.use(initReactI18next).init({
  lng: localStorage.getItem('lang') || 'en', // Langue initiale : récupère celle stockée dans localStorage ou utilise 'en' par défaut
  fallbackLng: 'en', // Langue de secours si une clé n'existe pas dans la langue choisie
  interpolation: { escapeValue: false }, // Configuration pour insérer des variables dans les textes ; escapeValue:false désactive l'échappement HTML (React s'en charge)
  resources: {
    en: { translation: require('../public/locales/en/translation.json') }, // Fichier JSON anglais
    fr: { translation: require('../public/locales/fr/translation.json') }, // Fichier JSON français
    es: { translation: require('../public/locales/es/translation.json') }  // Fichier JSON espagnol
  }
});

export default i18n; // Export de l'instance i18n configurée pour l'utiliser dans toute l'application
```

Ensuite **Utiliser `t()` dans tes composants React** pour récupérer le texte traduit en fonction de la langue choisie :

exemple :
```ts
import { useTranslation } from 'react-i18next';

const HomePage = () => {
  const { t } = useTranslation();

  return (
    <div>
      <h1>{t('welcome')}</h1> {/* 👈 ira chercher la clé dans translation.json */}
      <button>{t('login')}</button>
    </div>
  );
};
```

# 3️⃣ CREER LE COMPOSANT POUR  CHANGER DE LANGUE

Créer le composant `<LanguageSwitcher>`**
🔄 Appeler `i18n.changeLanguage()` lorsque l’utilisateur sélectionne une langue

**Exemple :**

```ts
// Import du hook useTranslation fourni par react-i18next
import { useTranslation } from 'react-i18next';

const LanguageSwitcher = () => {
  // On récupère l'objet i18n qui permet de changer la langue
  const { i18n } = useTranslation();

  // Fonction qui change la langue et la sauvegarde dans le localStorage
  const changeLanguage = (lang: string) => {
    i18n.changeLanguage(lang);       // 💬 Change immédiatement la langue de l'app
    localStorage.setItem('lang', lang); // 🔒 Sauvegarde la langue choisie
  };

  return (
    <div style={{ display: 'flex', gap: '10px' }}>
      {/* Bouton anglais 🇬🇧 */}
      <button onClick={() => changeLanguage('en')}>
        🇬🇧 English
      </button>

      {/* Bouton français 🇫🇷 */}
      <button onClick={() => changeLanguage('fr')}>
        🇫🇷 Français
      </button>

      {/* Bouton espagnol 🇪🇸 */}
      <button onClick={() => changeLanguage('es')}>
        🇪🇸 Español
      </button>
    </div>
  );
};

export default LanguageSwitcher;
```
