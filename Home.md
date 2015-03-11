Details on adjusting FuzzyFilePaths. Current duplicate from README

## Getting started

- Follow the [tutorial](https://github.com/sagold/FuzzyFilePath/wiki/Tutorial:-Add-support-for-python-packages) to customize your filepath completions.
- Check [settings](https://github.com/sagold/FuzzyFilePath/wiki/Settings) for a detailed description of FuzzyFilePath customization options
- [Ask a question or post a bug](https://github.com/sagold/FuzzyFilePath/issues)

### completions are not suggested

Assuming no errors are logged on console, add a minimum scope rule as first item in settings.scopes. Go to
_Sublime Text | Preferences | Package Settings | FuzzyFilePath | Settings - User_ and add

```js
"scopes": [
	{
		"scope": ".",
		"auto": true,
		// add your extensions here:
		"extensions": ["css", "html", "js"]
	}
]
```

This will propose filepaths for the given extensions in all autocompletion requests. To adjust the trigger see
[settings](configuration_settings). To log trigger evaluation, in settings set `"log": true"`.



### absolute filepaths begin in wrong directory

set your `project_directory` either in project settings or user settings to the correct folder. `project_directory`
must be relative to your sublime project directory.


### relative filepaths are not pointing to the correct file

Relative filepaths point from the current file to the selected file. Folders are moved upwards until the target path
is reachable. i.e. in case of css filepaths, the starting path may be relative from the html file importing the styles.

Set `base_directory` in scope rules to point from project_directory to html file. This will always set the starting path of the trigger to `base_directory`.