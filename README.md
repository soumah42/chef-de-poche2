# 🍳 Chef de poche

**Un assistant cuisine qui t'aide à faire tes courses avec un budget fixe, à suivre ce qu'il reste dans tes placards et à cuisiner avec.**

👉 **[Essayer la démo](https://respectmmo-oss.github.io/chef-de-poche2/)** (application web installable sur téléphone)

## Le problème

Faire ses courses avec un budget serré, c'est jongler entre les prix, ce qu'on a déjà à la maison et ce qu'on veut cuisiner. Résultat : on dépense trop ou on jette.

## Ce que fait l'application

- 🛒 **Courses à budget fixe** : une liste de courses qui respecte le budget que tu donnes.
- 📦 **Suivi du stock** : ce qu'il reste chez toi, pour cuisiner avec avant d'acheter.
- 🧾 **Scan de tickets de caisse** : le stock se met à jour à partir d'une photo du ticket.
- 🎙️ **Mode vocal** : tu poses tes questions à voix haute pendant que tu cuisines.
- 💶 **Comparaison de prix** pour choisir où acheter.

## Comment je l'ai construit

- Cadrage des besoins, puis priorisation des fonctionnalités.
- Prototype construit avec **Claude** (assistant de développement) et l'**API Gemini** (IA de l'application).
- Améliorations successives à partir de **tests réels** avec des utilisateurs.

## Technique

- Application web progressive (PWA) : `index.html`, `manifest.webmanifest`, `sw.js` (s'installe sur l'écran d'accueil du téléphone).
- Hébergée sur GitHub Pages.
- **Clé API** : chaque utilisateur saisit sa propre clé Gemini dans les réglages ([aistudio.google.com/apikey](https://aistudio.google.com/apikey)). Aucune clé n'est écrite dans le code.

## Lancer en local

```bash
git clone https://github.com/respectmmo-oss/chef-de-poche2.git
cd chef-de-poche2
python -m http.server 8000   # puis ouvrir http://localhost:8000
```

## Auteur

Big_Ous · Master 2 Management Stratégique (Paris-Saclay) · École 42
