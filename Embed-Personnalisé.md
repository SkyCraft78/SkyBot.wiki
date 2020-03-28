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

```
s!embed load aide #général
```
> Il enverra dans le salon #général l'embed Aide, tout en supprimant votre commande.

```
s!embed load aide 692735105512374343
```
> Il enverra dans le salon, avec l'ID 692735105512374343, l'embed Aide, tout en supprimant votre commande.

## Personnaliser le Titre et la Description : 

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

### Description :

Voici les commandes permettant de personnaliser la description : 
```
s!embed edit <nom de l'embed> description <titre>
```
Pour notre cas, nous aimerions que l'embed `Aide` est comme titre `Tapez la commande {P}help !`. Voici donc la commande à effectuer :

```
s!embed edit aide description Tapez la commande {P}help !
```
> NOTE : Dans la description, c'est possible de sauter des lignes. Le `{P}` sera remplacé par le préfix configuré.

> Plus d'info sur les PlaceHolders ICI !
 