easympv features an JSON-based API which can be used by other mpv plugins to access easympv features.
The way this works is similar to APIs on the web.  
A plugin (we will refer to this as `sender`) sends a request to easympv and receives a response, where requests and responses are matched by a `context`.

# Sending Requests
The basic command looks like this:  
`mp.commandv("script-message-to",TARGET,DATA1,DATA2[,DATAn...]);`  
Where `TARGET` is the recipient.
The `DATA` arguments are completely arbitrary and are chosen by the recipient.
  
Let's fill in the blanks:  
`mp.commandv("script-message-to","easympv","json",JSON.stringify(REQUEST_OBJECT_GOES_HERE));`
 - As you can see, the recipient is simply `easympv`. It is possible for plugins to set custom names, but by default it is just the script name.
 - easympv uses the first data argument as a message type. Currently only `json` is implemented. This is because easympv _might_ add another, lua-friendlier message type down the line.  
 - Finally, a JSON string containing the actual request. See the examples below for more information.

For more information on `script-message-to` read the [official mpv documentation](https://github.com/mpv-player/mpv/blob/master/DOCS/man/input.rst#input-commands-that-are-possibly-subject-to-change) (CTRL+F for it).

# Commands
List of implemented commands:
|Command|
|---|
|[createmenu](#createmenu)|
|[removemenu](#removemenu)|
  

## <a name="createmenu"></a> Create Menu

### Purpose
This command lets any plugin create a menu in easympv.  
At least for now, these menus are immutable after creation.  
One way around this would be to first remove and then recreate a menu to change its values.    
  
When the user interacts with such a menu, a JSON string containing the actions will be sent to `sender`.  
Using the previously designated `context`, a pseudo-callback function can be created to react accordingly.

### Syntax

|Command|Argument(s)|
|---|---|
|`createmenu`|JSON object|

The JSON object should look like this:

- Key "menuName" -> String
- Key "menuSettings" -> Object  
    - Same as [native menus](https://github.com/JongWasTaken/easympv/blob/master/scripts/easympv/MenuSystem.js#L29)
- Key "menuItems" -> Array of Objects
    - Same as [native menus](https://github.com/JongWasTaken/easympv/blob/master/scripts/easympv/MenuSystem.js#L29)

### Example Request
```
{
    "sender": "your-script-name-here",
    "context": "my-super-unique-id",
    "command": "createmenu",
    "arguments": {
        "menuName": "My Awesome Menu",
        "menuSettings": {
            "title": "My Awesome Title",
            "description": "My Awesome Description",
            "descriptionColor": "ff0000"
        },
        "menuItems": [
            {
                "title": "Option 1",
                "item": "option1"
            },
            {
                "title": "Option 2",
                "item": "option2"
            }
        ]
    }
}
```

### Example Response
The user pressed enter on "Option 1":
```
{
    "sender": "easympv",
    "context": "my-super-unique-id",
    "data": {
        "event": "enter",
        "action": "option1"
    }
}
```

## <a name="removemenu"></a> Remove Menu

### Purpose
This command lets a plugin remove a previously created menu.  
It will only work if the `sender` is also the owner of the menu.

### Syntax

|Command|Argument(s)|
|---|---|
|`removemenu`|None (empty object)|

The menu is not identified by its name, but rather by its associated owner (`sender`) and `context`.

### Example Request
This would remove the menu we created in the previous example.
```
{
    "sender": "your-script-name-here",
    "context": "my-super-unique-id",
    "command": "removemenu",
    "arguments": {}
}
```
The `sender` will receive an immediate generic response.
