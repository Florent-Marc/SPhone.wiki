
## Mod installation

Pour installer le mod, rendez-vous [ici](https://github.com/Florent-Marc/SPhone/releases/). Insérez le sur le **serveur** et le **client**.

## Database Installation

Afin de simplifier le stockage des données, le mod nécessite la création d'une base de donnée. Plusieurs options s'offrent à vous, vous pouvez connecter le mod à une base de donnée SQL, utiliser du sqlite pour un fonctionnement local. À l'avenir l'usage de MongoDB est prévu.


Afin d'établir la connexion entre la base donnée et le serveur, le mod va créer un fichier [bdd.properties](https://github.com/Florent-Marc/SPhone/blob/main/run/bdd.properties). 


Pour MySQL, les propriétés `url`, `user` et `password` (voir exemple). (Pour l'installation de mysql, chercher sur internet de nombreux tutoriels existent déjà. Comme [Celui-ci](https://dev.mysql.com/doc/refman/8.0/en/linux-installation-apt-repo.html).

Voici un exemple pour MySQL: 

```
dbtype=mysql
url=jdbc:mysql://[IP DE LA BDD]:[PORT DE LA BDD]/[NOM DE LA BDD]?useUnicode=true&useJDBCCompliantTimezoneShift=true&useLegacyDatetimeCode=false&serverTimezone=UTC&autoReconnect=true
user=
password=
dbtype=mysql
```
`user` et `password` permettent de renseigner les identifients de connexion à la base de donnée.

Et voici un exemple pour SQLITE :

```
dbtype=sqlite
```
*Le mod va automatiquement créer un fichier `sphone.db`. Si vous voulez éditer ce fichier différents logiciels sont disponible : [DB Browser for SQLITE](https://sqlitebrowser.org).*
> ⚠️ À vos risques et périls d'utiliser SQLITE.

## Mod customisation

Si vous souhaitez personnaliser le mod (par exemple: le nom de la ville dans l'application Météo), vous pouvez éditer les fichiers .lang du mod.
Vous y trouverez plusieurs propriétés comme : `sphone.meteo.cityname` qui permet de modifier le nom de la ville affichée dans l'application.

_(WIP)_
- Il est possible d'ajouter des fonds d'écran en éditant le fichier backgrounds.json dans `assets/sphone/ui/backgrounds/backgrounds.json`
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


- Vous pouvez changer le format de l'heure indiqué ici : <img src="https://github.com/Florent-Marc/SPhone/assets/52745120/522b1940-6efd-4fcf-90f2-2d40c903c716" height="50px">

en modifiant dans le fichier .lang la valeur `sphone.timeformat`.

> _Note: la propriété `id` doit être unique._