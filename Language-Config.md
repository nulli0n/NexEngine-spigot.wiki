Each plugin depends on NexEngine has a `/lang/` folder with configs of translatable messages for different languages. There are some tips and features you can use to customize your messages and redefine the plugin style.

# Creating Language
To create a new language config, use the following filename pattern: `messages_` + your language code. For example, `messages_ru.yml`. Then, in plugin **config.yml** in `Plugin.Language` option set your language code, `ru` in this example. 

# Message Options
For almost every message (except a few special ones) you can set options to change it for your needs.  
Use the following pattern before the message to set options: `{message: ~option1: value; ~option2: value;}`, Where `option1` and `option2` are option names, and `value` is option value. Note, that every option starts with a **tilde (~)** prefix and ends with a **semicolon (;)**.

**List of Options:**
* **Type**. Sets the message output type.  
  Allowed values: `CHAT`, `NONE`, `ACTION_BAR`, `TITLES`. If this option is missed, `CHAT` type will be used.
  ```yaml
  Test_Message: '{message: ~type: ACTION_BAR;}&eHello!'
  ```

* **Prefix**. Sets if message will have a plugin prefix.  
  By default, every message will have a plugin prefix until you set prefix option to false.
  ```yaml
  Test_Message: '{message: ~prefix: false;}&eHello!'
  ```

* Sound: Plays a specified sound to the message receiver.  
  Navigate to the [Sound](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html) page for a list of all sound names.
  ```yaml
  Test_Message: '{message: ~sound: ENTITY_PLAYER_LEVEL_UP;}&eHello!'
  ```

* **Fade In**, **Stay**, **Fade Out**. Sets how long in ticks it takes _(for TITLES type only)_ for the message to appear and disappear.  
  If message with a **TITLES** type missing these options, it won't be displayed.
  ```yaml
  Test_Message: '{message: ~type: TITLES; ~fadeIn: 10; ~stay: 30; ~fadeOut: 20;}&eHello!'
  ```

# JSON Formatting
For almost every message (except a few special ones) you can apply custom JSON formatting. You can use as many json formats in the same message as you want.  
Use the following pattern somewhere in message to apply JSON formatting: 
 
```yaml
Sample message with a custom {json: ~text: YOUR TEXT HERE; ~option1: value; ~option2: value;}
```

Where `text` is your text to which you want apply the JSON formatting. It's necessary option.  
Where `option1` and `option2` are option names, and `value` is option value. Note, that every option starts with a **tilde (~)** prefix and ends with a **semicolon (;)**.  
You can use only one **Hover** and **Click** options for each JSON element.

**JSON Hover Options:**
* **Show Text**. Shows a text when you hover cursor over the message.  
  Use \| to break the line.
  ```yaml
  Test_Message: '{json: ~text: &eHello!; ~showText: &eHover Text|&aLine 1|&bLine 2;}'
  ```

* **Show Item**. Displays itemstack info/meta when you hover cursor over the message.  
  **Note:** You need a **Base64** value of the item stack to display it. In this example we used base64 value of the Air item. 
  ```yaml
  Test_Message: '{json: ~text: &eItem; ~showItem: k00010004qb4006mqqbeclhn4ob6egt62qbi0400agrfeln78080;}'
  ```

**JSON Click Options:**
* **Run Command**. Force player to run a command <s>or send a chat message</s> (No longer works since 1.19).  
  To make it run a command, add a slash / to it. <s>Otherwise a chat message will be sent.</s>
  ```yaml
  Test_Message: '{json: ~text: &eClick Me!; ~runCommand: /spawn;}'
  ```

* **Suggest Command**. Insert text into the player's chat box.
  ```yaml
  Test_Message: '{json: ~text: &eClick Me!; ~suggestCommand: /spawn;}'
  ```

* **Open URL**. Promts the player to open specified link.  
  **Note:** Make sure your link starts with `www` or `http(s)://` otherwise it will not work!
  ```yaml
  Test_Message: '{json: ~text: &eOpen Link!; ~openUrl: http://google.com/;}'
  ```

* **Copy to Clipboard**. Copies text to player's clipboard.
  ```yaml
  Test_Message: '{json: ~text: &eCopy Text!; ~copyToClipboard: Some copied text...;}'
  ```

# Split Message into Lines
You can split messages into multiple lines and vice versa - set multi-line messages to a single line. This can be done through two ways: Adding the line breaker `/n`, and using the YAML list syntax.

**Let's consider an example:**
```yaml
Test_Message: '{message: ~type: TITLES; ~fadeIn: 10; ~stay: 30; ~fadeOut: 20;}&eHello! /n &7Have a nice day!'
```
Here we used the line breaker `/n`, spaces will be trimmed, and on plugin load it will be converted to a list like this:

```yaml
Test_Message:
  - '{message: ~type: TITLES; ~fadeIn: 10; ~stay: 30; ~fadeOut: 20;}'
  - '&eHello!'
  - '&7Have a nice day!'
```

As you can see, we put message options on it's own line. It will be converted to an empty line and will be skipped in game. As we set message type to TITLES, it can't display more than 2 lines.

**Please note:** If you want to use empty lines in your messages, leave at least one color code in them instead of making it completely empty, otherwise they won't be displayed. 