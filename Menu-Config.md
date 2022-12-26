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
This is very basic example of GUI items. Check [Item Options](https://github.com/nulli0n/NexEngine-spigot/wiki/Configuration-Tips#item-sections) page for item settings.