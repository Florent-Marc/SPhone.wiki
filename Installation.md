
## Mod installation

Pour installer le mod, rendez-vous [ici](https://github.com/Florent-Marc/SPhone/releases/). Insérez le sur le **serveur** et le **client**.

## Database Installation

Afin de simplifier le stockage des données, le mod nécessite la création d'une base de donnée SQL. (Pour l'installation de mysql, chercher sur internet de nombreux tutoriels existent déjà. Comme [Celui-ci](https://dev.mysql.com/doc/refman/8.0/en/linux-installation-apt-repo.html).

Afin d'établir la connexion entre la base donnée et le serveur, le mod va créer un fichier [bdd.properties](https://github.com/Florent-Marc/SPhone/blob/main/run/bdd.properties). 

En voici un exemple : 

```
url=jdbc:mysql://127.0.0.1:3306/phone?useUnicode=true&useJDBCCompliantTimezoneShift=true&useLegacyDatetimeCode=false&serverTimezone=UTC&autoReconnect=true
user=root
password=
```

La partie URL ce complète ainsi : `mysql://[IP DU SERVEUR SQL]:[PORT DU SERVEUR]/[NOM DE LA BASE DE DONNÉE]?useUnicode=true&useJDBCCompliantTimezoneShift=true&useLegacyDatetimeCode=false&serverTimezone=UTC&autoReconnect=true`.

`user` et `password` permettent de renseigner les identifients de connexion à la base de donnée.

## Mod customisation

Si vous souhaitez personnaliser le mod (par exemple: le nom de la ville dans l'application Météo), vous pouvez éditer les fichiers .lang du mod.
Vous y trouverez plusieurs propriétés comme : `sphone.meteo.cityname` qui permet de modifier le nom de la ville affichée dans l'application.

_(WIP)_
Il est possible d'ajouter des fonds d'écran en éditant le fichier backgrounds.json dans `assets/sphone/ui/backgrounds/backgrounds.json`
Il suffit d'ajouter un éléments au fichier JSON ainsi : 

```
{
  "backgrounds":[
      {
          "id":"exemple",
          "name":"Exemple",
      }
  ]
}
```
L'image doit être sithuée ainsi : `assets/sphone/textures/ui/background/[ID].png`
> _Note: la propriété `id` doit être unique._