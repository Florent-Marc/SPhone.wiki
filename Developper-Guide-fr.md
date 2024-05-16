# Afin d'ouvrir un maximum le mod à la communauté nous avons fais en sorte que la création d'addons soit possible.

## Installation

Pour implémenter le mod, vous pouvez l'implémenter en tant que librairie dans votre `build.gradle`.
```java
dependencies {
    compile fileTree(dir: 'libs', include: '*.jar')
}
```

### Events

Afin de créer des applications, accéder aux actions des joueurs, il est possible d'utiliser des évènements mis à disposition : 

### SimRegisterEvent

Cet évènement est déclenché lors de l'enregistrement d'une carte SIM.

| Méthode     | Valeur retournée | Description                                            |
|-------------|------------------|--------------------------------------------------------|
| getNumero() | String           | Le numéro de téléphone attribué à la carte SIM.        |
| getSim()    | String           | Le numéro attribué à la carte SIM.                     |
| getPlayer() | EntityPlayer     | Le joueur ayant déclanché la création de la carte SIM. |

### InitAppEvent

Cet évènement est déclenché lors de l'initialisation des applications.
> :warning: Client only


| Méthode                | Valeur retournée     | Description                                                            |
|------------------------|----------------------|------------------------------------------------------------------------|
| getApps()              | List<AppManager.App> | Liste des applications enregistrées.                                   |
| addApp(AppManager.App) | N/A                  | Permet d'enregistrer une application personalisée (voir documentation) |

**Exemple :**
```java
        event.getApps().add(new AppManager.App(() -> new GuiCalculator(new GuiHome().getGuiScreen()).getGuiScreen(),
                new ResourceLocation(SPhone.MOD_ID, "textures/ui/icons/calculator.png"),
                "Calculatrice",
                "1.0",
                false,
                false,
                null
        ));
```

### CallEvent

* CallEvent.JoinCall

Cet évènement est appellé lorsqu'un joueur rejoint un appel.

| Méthode         | Valeur retournée | Description                        |
|-----------------|------------------|------------------------------------|
| getPlayer()     | EntityPlayer     | Joueur cible.                      |
| getCallNumber() | String           | Numéro de la personne qui appelle. |

* CallEvent.LeaveCall

Cet évènement est appellé lorsqu'un joueur quitte un appel.

| Méthode         | Valeur retournée | Description                        |
|-----------------|------------------|------------------------------------|
| getPlayer()     | EntityPlayer     | Joueur cible.                      |
| getCallNumber() | String           | Numéro de la personne qui appelle. |

## Création d'une application

Afin de créer une application, vous pouvez créer une classe qui hérite de `GuiBase`.

### Le constructeur
Voici un constructeur exemple : la classe GuiBase prend en argument le menu qu'il va afficher lorsr
```java
    public GuiCalculator(GuiScreen parent) {
        super(parent);
    }
```

### Initialisation du Gui

Afin d'afficher du contenu dans votre Gui il faut utiliser la méthode GuiInit() 
Voici un exemple : 
```java
    @Override
    public void GuiInit() {
        super.GuiInit();

        add(this.getRoot());
      

    } 
```

Cet exemple va simplement afficher la base du téléphone.

### Feuille de style

Vous pouvez ajouter vos propres feuilles de style ainsi : 

```java
    public List<ResourceLocation> getCssStyles() {
        List<ResourceLocation> styles = new ArrayList<>();
        styles.add(super.getCssStyles().get(0));
        styles.add(new ResourceLocation("sphone:css/calculator.css"));
        return styles;
    }
``` 
### Éléments personnalisés

Si vous souhaitez ajouter des éléments personnalisés ainsi : 

```java
getRoot().add(myelement);
``` 

> à ajouter dans le GuiInit()

### L'interface @AppDetails

Cette interface à préciser dans le GUI associé à une application. Il est optionnel mais recommandé. Il permet de cacher une application du menu (application de développement par exemple). Mais également de rendre une application téléchargeable (quand il y aura un store).

Définition de AppType : 

| Valeur       	| Signification                                      	|
|--------------	|----------------------------------------------------	|
| SYSTEM       	| Application impossible à désinstaller.             	|
| DEFAULT      	| Application présente par défaut dans le téléphone. 	|
| DOWNLOADABLE 	| Application téléchargeable dans le store.          	|

Exemple : 

```java
@AppDetails(type = AppType.SYSTEM)
public class GuiSettingList extends GuiBase {
    ...
}
```
# TODO: Classes utiles