# scorefront

Site statique "ScoreCenter" affichant des résultats et prochains matchs.

Structure du projet:

- `index.html` — page d'accueil
- `resultats.html` — page des résultats
- `assets/main.js` — logique front (fetch vers l'API)
- `assets/style.css` — styles

Déploiement recommandé:

- Héberger l'API séparément (ex: Render) et le front comme "Static Site" (Render, Netlify, GitHub Pages).
- Si vous voulez servir API + front depuis le même service, ajouter un serveur Express qui sert les fichiers statiques.

Commandes utiles (PowerShell):

```powershell
cd "C:\Users\mathb\Desktop\MS IHME\Cours\scorefront"
git init
git add .
git commit -m "Initial commit"
```

Créer le dépôt distant et pousser (avec GitHub CLI `gh` installé et authentifié):

```powershell
gh repo create <votre-utilisateur>/scorefront --public --source=. --remote=origin --push
```

Ou via Git standard après création du repo sur GitHub:

```powershell
git remote add origin https://github.com/<votre-utilisateur>/scorefront.git
git branch -M main
git push -u origin main
```

Notes:
- Si le front et l'API sont sur des domaines différents, assurez-vous que l'API autorise CORS.
- Remplacez `<votre-utilisateur>` par votre nom d'utilisateur GitHub.
