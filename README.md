# Ancienne vitrine anisayari.fr

Le domaine public renvoie vers [anisayari.com](https://anisayari.com/), le site à actualiser. La page Jekyll est conservée comme copie de secours. Le fichier `CNAME` décrit le domaine associé à Pages ; ce n’est ni une instruction de modifier le DNS, ni une garantie de redirection pour tous les anciens chemins.

Thème [Portfolio Jekyll](https://github.com/LeNPaul/portfolio-jekyll-theme) de Len Paul. Voir [LICENSE.md](LICENSE.md).

## Reconstituer le rendu hors publication

Sous Linux, avec Ruby 3.2.3 et Bundler (version en fin de `Gemfile.lock`) :

```sh
export BUNDLE_FROZEN=true BUNDLE_PATH="$HOME/.cache/jekyll-archive"
bundle install
bundle exec jekyll build --trace
find _site -type f \( -name '*.html' -o -name '*.xml' \) | LC_ALL=C sort
```

Le verrou fixe les dépendances du rendu local. Comparer les routes, pas les horodatages du flux. Cette recette d’archive n’expose aucun serveur. GitHub Pages peut utiliser sa propre chaîne. L’ancienne documentation du thème figure dans la révision `9453d8f6cc728759ec1aaeaf89529945b5feadf6`.
