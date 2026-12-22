## Portfolio de Florian Chapoullié-Pino

Portfolio personnel de Florian Chapoullié-Pino, développeur full-stack IA en alternance chez Leveria et étudiant en deuxième année de Master Informatique à La Rochelle Université.
**Site en ligne :** [fchapoulliep.github.io](https://fchapoulliep.github.io/)

## Contenu du portfolio
- **Accueil :** présentation, puis les expériences avec leur texte complet, et un sommaire qui suit le défilement sur grand écran.
- **Thèmes sombre et clair :** le site s'ouvre en sombre ; un bouton de la barre bascule en clair, le nouveau thème s'ouvrant en cercle depuis le bouton.
- **Contact :** formulaire d'envoi de message et adresse e-mail de contact.
- **CV :** accès direct au CV au format PDF.
- **Retours d'expérience :** documents détaillés sur les projets suivants :
	- Odomo
	- Biosphere 7
	- Machine virtuelle
	- SQL
	- Site web
	- SWOT
	- Symfony
	- Chiffrement de Kifli
	- Tableau associatif

Le portfolio propose également des liens vers [LinkedIn](https://www.linkedin.com/in/florianpino/) et [GitHub](https://github.com/fchapoulliep).

## Technologies utilisées
- React 18 et TypeScript
- React Router (routeur de données, `createBrowserRouter`) pour la navigation entre les pages, avec de vraies adresses (`/contact`). Seul ce routeur joue les View Transitions demandées par `<Link viewTransition>` : depuis l'index de l'accueil, le numéro et le titre cliqués glissent jusqu'à leur section des retours d'expérience. GitHub Pages ne connaît que des fichiers : le build copie `index.html` pour chaque route (`contact.html`, `retours-experience.html`) et en `404.html`. Une nouvelle route s'ajoute donc dans `src/components/App.tsx` et dans `src/pageMeta.ts` : c'est cette liste que lit `vite.config.ts` pour écrire les pages et le `sitemap.xml`.
- Tailwind CSS 4, avec les tokens du design system personnel (couleurs, polices Comfortaa et Nunito, rayons, monogramme FC) dans `src/index.css`
- Icônes Lucide (`lucide-react`) ; les entreprises de la frise et les outils des projets se montrent par leur logo officiel (`public/logos/`), qui appartient à sa marque et ne sert qu'à l'identifier
- IntersectionObserver du navigateur pour les apparitions au défilement (décalées de 50 ms sur l'accueil) et le sommaire des retours d'expérience ; la frise des expériences se dessine au défilement, et survoler une ligne d'une liste estompe ses voisines. Tout reste immobile quand le système demande moins d'animations.
- EmailJS (`@emailjs/browser`) pour l'envoi du formulaire de contact
- Vite pour le développement et le build, Vitest pour les tests

## Lancer en local
- `npm install`, puis `npm start` (serveur de développement Vite)
- `npm test` pour les tests, `npm run build` pour le build dans `build/`
- `npm run deploy` construit le site et pousse `build/` sur la branche `gh-pages`, que GitHub Pages sert telle quelle. Pousser sur `main` ne met donc rien en ligne.

## Racine du domaine
Depuis le 2026-11-09, le portfolio est la racine du domaine GitHub Pages : le dépôt s'appelle `fchapoulliep.github.io` (il s'appelait `portfolio` et répondait sous `/portfolio/`), et les dex restent servis sous leur propre chemin (`/3dpokedex/`, `/dragondex3d/`, etc.). À ce titre, le site porte pour tout le domaine :
- **La validation Google Search Console** (balise `google-site-verification` de `index.html`), qui couvre aussi les dex.
- **Le nom du site et le favicon** que Google affiche au-dessus des résultats de chaque site du domaine, dex compris : il les lit une seule fois, sur la racine.
- **Le `robots.txt` du domaine** (`public/robots.txt`), le seul que lisent les robots : il liste le sitemap de chaque site, à compléter à chaque nouveau site.

Les anciennes adresses en `/portfolio/` continuent de répondre : le build écrit dans `portfolio/` une page de redirection par page et une copie des images chargées depuis d'autres sites (logo de la signature d'e-mail, image d'aperçu des liens) ; toute autre ancienne adresse, comme un PDF des retours d'expérience, tombe sur `404.html`, et l'application la renvoie au même chemin à la racine.
