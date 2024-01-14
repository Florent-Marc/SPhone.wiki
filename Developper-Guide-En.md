## Addon Creation

To open up the mod to the community, we have ensured that creating addons is possible.

## Installation

To implement the mod, you can include it as a library in your `build.gradle`.
```groovy
dependencies {
    compile fileTree(dir: 'libs', include: '*.jar')
}
```

### Events

To create applications and access player actions, you can use the provided events:

### SimRegisterEvent

This event is triggered when a SIM card is registered.

| Method      | Return Value | Description                                        |
|-------------|--------------|----------------------------------------------------|
| getNumero() | String       | The phone number assigned to the SIM card.         |
| getSim()    | String       | The number assigned to the SIM card.               |
| getPlayer() | EntityPlayer | The player who triggered the SIM card creation.    |

### InitAppEvent

This event is triggered during the initialization of applications.
> ⚠️ Client only

| Method                | Return Value           | Description                                                   |
|-----------------------|------------------------|---------------------------------------------------------------|
| getApps()             | List<AppManager.App>   | List of registered applications.                               |
| addApp(AppManager.App)| N/A                    | Allows registering a custom application (see documentation). |

**Example:**
```java
event.getApps().add(new AppManager.App(() -> new GuiCalculator(new GuiHome().getGuiScreen()).getGuiScreen(),
                new ResourceLocation(SPhone.MOD_ID, "textures/ui/icons/calculator.png"),
                "Calculator",
                "1.0",
                false,
                false,
                null
        ));
```

### CallEvent

* CallEvent.JoinCall

This event is called when a player joins a call.

| Method         | Return Value | Description                           |
|----------------|--------------|---------------------------------------|
| getPlayer()    | EntityPlayer | Target player.                        |
| getCallNumber()| String       | Number of the person making the call. |

* CallEvent.LeaveCall

This event is called when a player leaves a call.

| Method         | Return Value | Description                           |
|----------------|--------------|---------------------------------------|
| getPlayer()    | EntityPlayer | Target player.                        |
| getCallNumber()| String       | Number of the person making the call. |

## Creating an Application

To create an application, you can create a class that inherits from `GuiBase`.

### The Constructor
Here is an example constructor; the `GuiBase` class takes the menu it will display as an argument:
```java
public GuiCalculator(GuiScreen parent) {
    super(parent);
}
```

### Gui Initialization

To display content in your GUI, use the `GuiInit()` method. Here's an example:
```java
@Override
public void GuiInit() {
    super.GuiInit();

    add(this.getRoot());
}
```

This example will simply display the base of the phone.

### Style Sheet

You can add your own style sheets like this:
```java
public List<ResourceLocation> getCssStyles() {
    List<ResourceLocation> styles = new ArrayList<>();
    styles.add(super.getCssStyles().get(0));
    styles.add(new ResourceLocation("sphone:css/calculator.css"));
    return styles;
}
```

### Custom Elements

If you want to add custom elements like this:
```java
getRoot().add(myElement);
```
> Add this in the `GuiInit()` method.

### @AppDetails Interface

This interface needs to be specified in the GUI associated with an application. It is optional but recommended. It allows hiding an application from the menu (e.g., a development application) and making an application downloadable (when there is a store).

Definition of AppType:

| Value         | Meaning                                               |
|---------------|-------------------------------------------------------|
| SYSTEM        | Application impossible to uninstall.                  |
| DEFAULT       | Application present by default in the phone.          |
| DOWNLOADABLE  | Application downloadable from the store.              |

Example:
```java
@AppDetails(type = AppType.SYSTEM)
public class GuiSettingList extends GuiBase {
    ...
}
```
# TODO: Useful Classes