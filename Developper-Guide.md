# Afin d'ouvrir un maximum le mod à la communauté nous avons fais en sorte que la création d'addons soit possible.

## Installation

Pour implémenter le mod, vous pouvez l'implémenter en tant que librairie dans votre `build.gradle`.
```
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

Cet évènement est déclanché lors de l'initialisation des applications.
> :warning: Client only


| Méthode                | Valeur retournée     | Description                                                            |
|------------------------|----------------------|------------------------------------------------------------------------|
| getApps()              | List<AppManager.App> | Liste des applications enregistrées.                                   |
| addApp(AppManager.App) | N/A                  | Permet d'enregistrer une application personalisée (voir documentation) |

**Exemple :**
```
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