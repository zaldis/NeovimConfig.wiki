# NVIM Debugger Manual

## Breakpoints
Before starting debug session it's necessary to set breakpoints. There are two ways to do so:

1. Run DAP command `:DapToggleBreakpoint`
2. Run hotkey `Leader` + `d` + `b` (**Note:** `Leader` is the `\` button)

Breakpoints will be displayed as red circles (see example below).

![image](https://user-images.githubusercontent.com/38065313/200162049-05064741-be8c-4246-ad3d-ff9a49d842f9.png)


## Debug local file
There are two ways to run debugger on a local file:

1. Run DAP command: `:DapContinue`
2. Run hotkey: `<F5>`

Then it's necessary to chose `Launch file` option (see example below).

![image](https://user-images.githubusercontent.com/38065313/200162691-23b8891b-f7ca-4cd5-8201-f2a06bc993f5.png)


## Debug Django project
To run debugger for Django project it's necessary to do the same thing as for local file. But U should select `Launch Django` option.
Then U also have to enter the relative path to the project's directory from the current directory (project's directory contains `manage.py` file).

**Note:** Editor asks you automatically for entering relative path to project's directory (see example below).
![image](https://user-images.githubusercontent.com/38065313/200162823-29131d22-a806-4240-8a82-e0a4c69d0ce0.png)

