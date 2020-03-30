Avec la version premium de SkyBot, vous pouvez créer vos propres commandes !
Le préfix et le type (Embed ou Texte) peut être modifier.

# Commande de Texte : 

Pour créer la première commande, il vous faudra un ID, ainsi que la commande en elle-même.

```
s!cmd create <id> <commande>
```

Par exemple, nous voudrions que le bot envoie le message `Salut à toi <la mention du joueur> !` quand les membre feront la commande `/salut`. Voici la marche à suivre : 

```
s!cmd create salut /salut
```

La commande `/salut` à maintenant comme ID `salut`.
La commande étant crée, nous devons changer son message grâce à ça :

```
s!cmd texte <id> <message>
```

Pour notre cas, nous allons taper : 

```
s!cmd texte salut Salut à toi {MEMBRE_MENTION} !
```
> NOTE : Le `{MEMBRE_MENTION}` sera remplacé par un [PlaceHolder](https://github.com/SkyCraft78/SkyBot/wiki/PlaceHolders).

Maintenant, si on tape la commande `/salut`, le bot devrai vous répondre !

# Commande avec un Embed : 

Avant toute chose, vous devez créer un [Embed](https://github.com/SkyCraft78/SkyBot/wiki/Embed-Personnalis%C3%A9).
> NOTE : Je part du principe que bous avez déjà créé une Commande.

Comme pour ajouter du texte, nous avons cette commande : 

```
s!cmd embed <id de la commande> <id de l'embed>
``` 

Par exemple, ayant crée un Embed sous l'ID `joueur`, ma commande sera : 

```
s!cmd embed salut joueur
```

**Je rappelle que TOUT les [PlaceHolder](https://github.com/SkyCraft78/SkyBot/wiki/PlaceHolders) sont disponibles dans les 2 cas !**