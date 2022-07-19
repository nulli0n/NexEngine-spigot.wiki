All plugin GUIs are also fully customizable. You can add or remove items, change GUI behavior, add simple animations and change item actions.

Every GUI item has its own type, which defines default item action on click. Some GUIs can provide its own, additional types. Let's consider the default ones:
* **NONE** - Default item type, if no other was specified. Does nothing.
* **CLOSE** - Closes current GUI.
* **RETURN** - Returns to a previous menu (if supported).
* **PAGE_NEXT** - Opens next page (if supported and if there is any).
* **PAGE_PREVIOUS** - Opens previous page (if supported and if there is any).
* **CONFIRMATION_ACCEPT** - Confirm the operation (for confirmation GUIs).
* **CONFIRMATION_DECLINE** - Decline the operation (for confirmation GUIs).

Usually, all supported types are already present in default configs with special items. You can add or remove them if needed.

# Item Format
You can use [PlaceholderAPI](https://www.spigotmc.org/resources/6245/) in item names and lores.
Let's consider the following example:
```yaml
# This is section name for GUI items. It can be different sometimes, but usually always the same.
Content:
  # This is your unique item identifier.
  page_next:
    # This section defines item display options.
    Display:
      # This is your unique item display identifier. It can have custom conditions, we'll consider it a bit later.
      # If your item has only one display section, then use default name, otherwise your item may be not displayed.
      # Also, default display will be used when no other displays are available.
      default:
        # Item options. Go to Engine Formats for list of all options available.
        Item:
          Material: ENDER_EYE
          Name: '&e&lNext Page →'
    # Slots, where this item will be displayed.
    Slots: 37
    # Item type.
    Type: PAGE_NEXT

  page_previous:
    Display:
      default:
        Item:
          Material: ENDER_EYE
          Name: '&e&l← Previous Page'
    Slots: 43
    Type: PAGE_PREVIOUS

  return:
    Display:
      default:
        Item:
          Material: BARRIER
          Name: '&c&lClose'
    Slots: 40
    Type: CLOSE
```
This is very basic example of GUI items. Check [Item Options](https://github.com/nulli0n/NexEngine-spigot/wiki/Configuration-Tips#item-sections) page for item settings. Let's consider a bit complex one:
```yaml
Content:
  sample_item:
    Display:
      default:
        Item:
          Material: BARRIER
          Name: '&cAdmin Panel'
          Lore:
            - '&7You don't have permissions!'

      admin_access:
        # We also need to set a priority, so this item will be attempted to displayed first.
        # If no priority defined, it equals to zero.
        Priority: 1
        Item:
          Material: REPEATER
          Name: '&eAdmin Panel'
          Lore:
            - '&7Click to open admin panel.'

        # Here we add custom conditions to display different items for different players.
        # In this case we will display a button to enter the admin panel only for players with specific permission.
        # Go to Actions Engine page for more details about custom actions and conditions.
        # Keep in mind, that in Display Conditions, target name is predefined as player.
        Conditions:
          - '[PERMISSION] ~name: server.admin.panel;'

    Slots: 13
    Type: NONE
```
In this example, we created an item with two displays, one for normal players, and a one for admins, with higer priority, using conditions from [Actions Engine](http://77.222.60.131:8080/plugin/engine/actionsEngine/main). But this item will do nothing on click, because we did not defined custom actions for it. Now consider this example:
```yaml
Content:
  sample_item:
    Display:
      default:
        Item:
          Material: BARRIER
          Name: '&cAdmin Panel'
          Lore:
            - '&7You don't have permissions!'

      admin_access:
        Priority: 1
        Item:
          Material: REPEATER
          Name: '&eAdmin Panel'
          Lore:
            - '&7Click to open admin panel.'
        Conditions:
          - '[PERMISSION] ~name: server.admin.panel;'

    # Here we define custom actions for our item.
    Click_Actions:
      # This is Click Type that will be linked to our Actions.
      # In this case, actions will be executed on left click.
      # You can add actions for each click type on the same item.
      # Allowed types: LEFT, RIGHT, SHIFT_LEFT, SHIFT_RIGHT, MIDDLE.
      LEFT:
        # This is your unqiue identifier for Actions section.
        # Action sections executed in the same order as you set it in config.
        # Go to Actions Engine page for more details about custom actions and conditions.
        default:
          Conditions:
            List:
              - '[PERMISSION] ~name: server.admin.panel;'
            Fail_Actions: 'no_access'
          Action_Executors:
            - '[COMMAND_PLAYER] ~message: adminpanel;'

        no_access:
          Conditions: {}
          Action_Executors:
            - '[MESSAGE] ~message: You don't have permissions!;'

    Slots: 13
    Type: NONE
```
Now, our item will execute /adminpanel command when player has specific permission, otherwise it will send 'You don't have permissions!' message. We achieved that using [Actions Engine](http://77.222.60.131:8080/plugin/engine/actionsEngine).

# Item Animations
There is a possibility to add simple animations in GUI. Let's consider an example:
```yaml
Title: 'Animated Menu'
Size: 27

# We need to enable item animation by adding the following settings to our menu
Animation:
  # This is global animation interval, it defines how often (in ticks) items will attempt to change their displays.
  # For best results, all items animation interval should be divided on this value without remainder.
  Interval: 5

Content:
  light_panel:
    Display:
      default:
        Item:
          Material: BLACK_STAINED_GLASS_PANE
          Name: '&fBlack Panel'

      red:
        Item:
          Material: RED_STAINED_GLASS_PANE
          Name: '&cRed Panel'

      green:
        Item:
          Material: LIME_STAINED_GLASS_PANE
          Name: '&aLime Panel'

      yellow:
        Item:
          Material: YELLOW_STAINED_GLASS_PANE
          Name: '&eYellow Panel'

    # Here we define item animation settings.
    Animation:
      # Animation interval in ticks (20 ticks = 1 second)
      Interval: 5
      Switch:
        # Define an animation display list and order.
        # We do not include default display here, as it will be used only when animation is inactive or player don't met the display conditions.
        Display_Names: red,green,yellow
        # When player don't have access to some display(s), we can set this to true to skip such displays and do not change the item.
        Ignore_Unavailable_Displays: true

    Slots: 0,1,2,3,4,5,6,7,8
    Type: NONE
```