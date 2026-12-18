# Recettes du Lutin

Recueil de mes recettes. Les recettes trouvées ici sont pour la plupart des
transcriptions et/ou traductions vers le français de recettes que j'ai trouvées
et que je cuisine de temps en temps.

## Ceci est un site web

Vous pouvez voir les recettes mises en page sur <https://recettes.lelutin.ca/>

Ce site utilise [zensical](https://github.com/zensical/zensical)

### Afficher les modifications locales

Avec l'image docker de zensical on peut avoir une version locale du site web qui
se met à jour automatiquement dès qu'on modifie un fichier.

      podman pull docker.io/zensical/zensical:latest
      podman run --rm -it -p 8000:8000 -v .:/docs zensical/zensical

## Accès direct aux fichiers

Toutes les recettes sont en format Markdown. Si vous voulez accéder aux fichiers
markdown direct sans passer par le site web, vous trouverez tous les fichiers
sous `content/`.
