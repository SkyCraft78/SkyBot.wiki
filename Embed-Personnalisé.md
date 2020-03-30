Vous verrez, dans cette partie comment créer un Embed personnalisé. Je rapelle toute fois que les embed personnalisé sont pour les serveur Premium ! Cliquez [ICI](https://github.com/SkyCraft78/SkyBot/wiki/3.-Mode-Premium) pour en savoir plus.

## Création de L'Embed : 

Commencez par tapez la commande suivante : 
```
s!embed create <nom de l'embed>
```
> NOTE : Le Nom de l'embed ne dois PAS avoir d'espace. Il ne peut également pas exister 2 embeds avec le même nom.
Pour notre par, nous allons tapez 
```
s!embed create aide
```
Qui créera un embed avec comme nom `aide`.

## Afficher ou envoyer l'Embed : 

Maintenant que nous avons la base d'un embed, nous allons pouvoir l'envoyer dans un salon, ou juste l'afficher dans celui ou vous vous trouvez. Voici les commanndes : 

```
s!embed load aide
```
> Il enverra dans le salon l'embed Aide, tout en supprimant votre commande.

## Personnaliser le Titre, la Description et le Footer : 

### Titre : 

Voici les commandes permettant de personnaliser le titre : 
```
s!embed edit <nom de l'embed> title <titre>
```
Pour notre cas, nous aimerions que l'embed `Aide` est comme titre `Besoin d'Aide ?`. Voici donc la commande à effectuer :

```
s!embed edit aide title Besoin d'Aide ?
```
> NOTE : Dans le titre, c'est impossible de sauter des lignes.

### Titre : 

Voici les commandes permettant de personnaliser le footer : 
```
s!embed edit <nom de l'embed> footer <footer>
```
Pour notre cas, nous aimerions que l'embed `Aide` est comme footer `Demandé par <nom du membre>`, et que <nom du membre> sois remplacé par la personne qui a demandé l'embed. Voici donc la commande à effectuer :

```
s!embed edit aide footer Demandé par {MEMBRE_PSEUDO}
```
> NOTE : Dans le footer, c'est impossible de sauter des lignes, ou de mettre des mentions.

### Description :

Voici les commandes permettant de personnaliser la description : 
```
s!embed edit <nom de l'embed> description <titre>
```
Pour notre cas, nous aimerions que l'embed `Aide` est comme titre `Tapez la commande <préfix>help !`. <préfix> sera remplacé par le préfixe configuré de SkyBot. Voici donc la commande à effectuer :

```
s!embed edit aide description Tapez la commande {PREFIX}help !
```
> NOTE : Dans la description, c'est possible de sauter des lignes. Le `{PREFIX}` sera remplacé par le préfix configuré.

> Plus d'info sur les PlaceHolders [ICI](https://github.com/SkyCraft78/SkyBot/wiki/PlaceHolders) !
 