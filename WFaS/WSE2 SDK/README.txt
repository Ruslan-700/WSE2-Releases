To enhance the module system, add the contents of the _addon files to your original module files.
Some files (header_operations_addon.py) require that you append their contents at the end of the original file.

If you're not a modder you can safely ignore this folder and all the files in it.

For module specific settings edit module_config_template.ini and put to your module folder. Example file for NW. All settings in Documents\Mount&Blade Warband WSE2\rgl_config.ini.

Documentation
https://forums.taleworlds.com/index.php?threads/warband-script-enhancer.384882/#post-9126370

Releases
https://github.com/Ruslan-700/WSE2-Releases

Shaders
https://github.com/Ruslan-700/WSE2_Shader_Patch

Scene editor
The main menu's Edit menu opens any scene of the module for editing, under a mission template
that spawns nothing. Declare a mission template with the id wse2_scene_editor and the editor
will use yours instead - which is how to run your own triggers while a scene is being edited.
Give it no groups unless you mean troops to spawn into the editor, and remember its triggers
run on a game with no campaign behind it. The log says which template the editor took.

From Lua you do not need to declare one at all: the template exists before Lua starts, so
addTrigger("wse2_scene_editor", ...) hangs your own trigger on whichever template the editor
is using - ours or yours - with no module system rebuild.
