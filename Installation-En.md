## Mod Installation

To install the mod, go [here](https://github.com/Florent-Marc/SPhone/releases/). Insert it on both the **server** and the **client**.

## Database Installation

To simplify data storage, the mod requires the creation of a database. Several options are available; you can connect the mod to an SQL database or use SQLite for local operation. MongoDB usage is planned for the future.

To establish the connection between the database and the server, the mod will create a [bdd.properties](https://github.com/Florent-Marc/SPhone/blob/main/run/bdd.properties) file.

### MySQL

For MySQL, use the `url`, `user`, and `password` properties (see example). For MySQL installation, search the internet as numerous tutorials already exist, such as [this one](https://dev.mysql.com/doc/refman/8.0/en/linux-installation-apt-repo.html).

Example for MySQL:

```properties
url=jdbc:mysql://[DATABASE IP]:[DATABASE PORT]/[DATABASE NAME]?useUnicode=true&useJDBCCompliantTimezoneShift=true&useLegacyDatetimeCode=false&serverTimezone=UTC&autoReconnect=true
user=
password=
dbtype=mysql
```
`user` and `password` are used to provide the database connection credentials.

And here's an example for SQLITE:

```properties
dbtype=sqlite
```
*The mod will automatically create a file `sphone.db`. If you want to edit this file, various software is available: [DB Browser for SQLITE](https://sqlitebrowser.org).*
> ⚠️ Use SQLITE at your own risk.

## Mod Customization

If you want to customize the mod (e.g., the city name in the Weather application), you can edit the .lang files of the mod. You will find several properties such as `sphone.meteo.cityname` to modify the displayed city name in the application.

_(WIP)_
- You can add wallpapers by editing the `backgrounds.json` file in `assets/sphone/ui/backgrounds/backgrounds.json`.
Simply add an element to the JSON file like this:

```json
{
  "backgrounds":[
      {
          "id":"example",
          "name":"Example"
      }
  ]
}
```
The image should be located like this: `assets/sphone/textures/ui/background/[ID].png`

- You can change the time format displayed here: <img src="https://github.com/Florent-Marc/SPhone/assets/52745120/522b1940-6efd-4fcf-90f2-2d40c903c716" height="50px">

by modifying the value `sphone.timeformat` in the .lang file.

> _Note: The `id` property must be unique._