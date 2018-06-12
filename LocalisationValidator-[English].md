This is a small program. It's purpose - update the lang files with the new fields from the original (english) without modifying existing lines.

---
### Usage
1. Grab yourself a [**latest release**](https://github.com/Vlad-00003/LocalisationValidator/releases) *you only need the exe, the over files is just a hash sum*
2. Move the **LocalisationValidator.exe** to the **game's managed folder**. As it requires Assembly-CSharp.dll to ~~exist~~ run. For example: `D:\Games\Steam\steamapps\common\Shoppe Keep 2\Shoppe Keep 2_Data\Managed\LocalisationValidator.exe`
3. Run it.

The program creates the log file called `LocalisationValidator.log.txt`, so you can easily see wich fields (if any) was added.

Keep in mind - that as soon as you would run it - it would append text to your files and sort them the simular way `Language_English.txt` is sorted.

You also can specify path to the localization files as the argument:
+ Open command promt (cmd), navigate to the `Managed` folder and run `LocalisationValidator.exe <YOUR_PATH>`. Ex: `LocalisationValidator.exe D:\Games\Shoppe Keep 2\Localization`
+ Create a shortcut
  - Right click the program -> create shortcut
  - Open shortcut's properties
  - Add your path to the end of the **Target** field.

---

### Compiling
1. Download the repo *clone it wia git, download zip or open in VS, it doesn't matter*
2. Add refrence to the game's `Assembly-CSharp.dll`. *It requires to be able to use the JSONObject class*
3. ???
4. Profit =)

#### Troubles?
If you have any issues with it - open one [**here**](https://github.com/Vlad-00003/LocalisationValidator/issues/new)