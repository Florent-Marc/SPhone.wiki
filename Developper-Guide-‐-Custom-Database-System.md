# Ajout de système de base de donnée personnalisé

Si vous souhaitez ajouter votre système de base de donnée personnalisé, cela est ~réalisable~.
_WIP, Non disponible_

## 1. Enregistrer votre nouveau type de base de donnée 
NON OPÉRATIONNEL

## 2. Créer un classe qui implémente `DatabaseType`
### a. Les méthodes 
- la méthode getInstance() est appelée à chaque nouvel appel de la base de donnée.
Exemple avec MySQL : 
```
    public MySQL getInstance(){ // MySQL.java implements DatabaseType.
        if(c == null){ // c is a private static Connection variable.
            try{
                c = DriverManager.getConnection(url, log,pwd);
            } catch (SQLException e) {
                return null;
            }
        }
        return this;
    }
```

- la méthode `execute(String query)` est appelée à chaque requête, le contenu de cette requête est transmit directement à la base de donnée. Attention aux injections SQL. Vous pouvez également passer des arguments à cette requête avec `execute(String query, Object... args)`.
> ⚠️ Le système n'est pas opérationnel car pour l'instant ce sont des requête au format SQL. À l'avenir cela sera généralisé.

- Les méthodes `getData(String query)` et getData(String query, Object... args)` renvoient un `QueryResult` interprété en interne. Il est appelé quand le mod va cherches des infos dans la base de donnée.

- La méthode `checktables()` est appelée à l'initialisation du mod, elle s'assure de la présence de toutes les tables et les créent au besoin.

### b. Les exeptions

- Vous pouvez faire appel à `DatabaseException` dans le cadre d'une erreur en lien avec la base de donnée.

## 3. Et bien... C'est fini

Normalement si tout à été fait correctement, votre système devrait fonctionner de façon fluide et sans problèmes. Si besoin, envoyez-nous un message sur notre discord.