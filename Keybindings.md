### <a name="configuration_keybindings">Keybindings</a>

In addition to automatic filepath suggestions, keybindings may be set to trigger filepath completions, independent of
the current scope. While scope rules will be applied

- the **type** of the requested path (_relative_, _absolute_) may be set explicitly
- the replacements in **replace\_on\_insert** may be overriden
- the base directory for path resolution may be adjusted by **base\_directory** and
- extensions are adjusted by **extensions**

In _Sublime Text | Preferences | KeyBinding - User_ or <br />
_Sublime Text | Preferences | Package Settings | FuzzyFilePath | KeyBinding - Default_ add an object like

```js
{
	"keys": ["ctrl+alt+i"],
	"command": "insert_path"
}
```

This will trigger filepath suggestions on `ctrl+alt+i`, with the current scope rules defined in settings. To override
the _type_ of the path add an arguments object like:

```js
{
	"keys": ["ctrl+alt+i"],
	"command": "insert_path",
	"args": {
	    "type": "relative"
	}
}
```

To override replacements set

```js
{
    "keys": ["ctrl+shift+space"],
    "command": "insert_path",
    "args": {
        "replace_on_insert": [
        	["^[\\.\\./]*/bower_components/", ""]
        ]
    }
}
```


#### Examples
See _Sublime Text | Preferences | Package Settings | FuzzyFilePath | KeyBinding - Default_ for an up to date version

```js
[
    {
        "keys": ["ctrl+alt+space"],
        "command": "insert_path",
        "args": {
            "type": "relative",
            "base_directory": "dev/src",
            "extensions": ["css", "sass", "less", "png", "gif", "jpg", "svg"]
        }
    },
    {
        "keys": ["ctrl+shift+space"],
        "command": "insert_path",
        "args": {
            "type": "absolute",
            "replace_on_insert": [
            	["^[\\.\\./]*/bower_components/", ""]
            ]
        }
    }
]
```