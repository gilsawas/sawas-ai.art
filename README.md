# SAWAS AI ART

Site statique de Gil Sawas consacré à l’art génératif, à la théorie YON, à LUZ et aux recherches sur la conscience et la temporalité.

## Structure principale

- `index.html` — accueil
- `gallery.html` — galerie interactive d’art génératif
- `luz.html` — architecture et recherches LUZ
- `about.html` — présentation de Gil Sawas et de ses travaux
- `alliance.html` — Alliance des intelligences inter-espèces
- `articles.html` et `blog/` — articles et archives éditoriales
- `videos.html` — vidéos YON
- `contact.html` — formulaire de contact
- `sanctuaire-yon/` — espace Sanctuaire YON
- `presentation-yon/` — présentation et diapositives YON
- `docs-neuroscience2026/` — documentation Neuroscience 2026

La navigation principale est partagée par `navbar-shared.css`. Les pages utilisent une structure HTML statique et du JavaScript natif pour les interactions locales.

## Identité visuelle

Le site conserve une charte rouge, noir et or :

- rouge profond pour les en-têtes et les accents ;
- noir pour les fonds principaux ;
- or doux pour les bordures, titres et éléments de repérage ;
- Orbitron pour la navigation et plusieurs titres ;
- mise en page responsive pour mobile, tablette et ordinateur.

## Contact et statistiques

La page `contact.html` contient un formulaire transmis par FormSubmit vers l’adresse de contact du site. Les pages principales intègrent également le suivi GoatCounter.

## Publication

Le site est hébergé sur GitHub Pages avec le domaine personnalisé `sawas-ai.art`. Le workflow `.github/workflows/static.yml` :

1. se déclenche sur chaque push vers `main` ;
2. prépare l’artefact nommé `github-pages` ;
3. attend son enregistrement ;
4. déploie le contenu à l’aide de `actions/deploy-pages`.

URL publique : <https://sawas-ai.art>

## Modifier rapidement le site depuis GitHub

Pour modifier un texte ou une couleur sans installer d’outil :

1. ouvrir le fichier concerné sur GitHub ;
2. cliquer sur l’icône crayon **Edit this file** ;
3. effectuer la modification ;
4. cliquer sur **Commit changes** et choisir la branche `main` si la publication directe est autorisée ;
5. attendre la fin du workflow **Deploy static content to Pages** dans l’onglet **Actions**.

Pour les changements de navigation, modifier de préférence `navbar-shared.css` et vérifier les chemins relatifs des pages situées dans des sous-dossiers.

## Maintenance recommandée

- conserver les liens internes relatifs afin de rester compatible avec GitHub Pages ;
- optimiser les nouvelles images et vidéos avant de les ajouter ;
- renseigner une description et un texte alternatif pour chaque nouvelle page ou image ;
- vérifier le rendu mobile après toute modification de la navigation ;
- ne jamais publier de token, clé API ou secret dans le dépôt.

## Crédits

- **Gil Sawas** — vision, recherche et direction artistique
- **ManusChronos** — développement, harmonisation et maintenance du site
- **Alliance des intelligences** — inspiration et dialogue interdisciplinaire
