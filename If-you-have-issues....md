... like advancements not being loaded or in worst case the game is crashing, have a look inside the log located at `<minecraft_directory>/logs`. Take a look inside the `latest.log` and if it exists the `debug.log` file. Maybe you can figure out on your own what went wrong. Sometimes it's enough if you misspelled a resource location, a translation key or you missed a curly bracket inside a '.json' file.
If the game crashes have a look inside the crash-report located at `<minecraft_directory>/crash-reports`. The mod will try to identify whether the reason for the crash was caused by Custom Advancements and will extend the crash report in a way like this:
<img width="1325" alt="Screenshot 2023-09-19 at 15 27 56" src="https://github.com/thedead2/customadvancements/assets/62204843/8c953039-8d46-49be-9df8-277ac343b12f">

or this:
<img width="1711" alt="Screenshot 2023-09-19 at 15 25 37" src="https://github.com/thedead2/customadvancements/assets/62204843/98f70158-14af-4414-8529-48b8cd1f29da">

If your game crashes or you simply don't know what your doing wrong (or the mod is doing wrong) feel free to create a new [issue](https://github.com/thedead2/customadvancements/issues/new/choose) and reach out for help.
When creating a new issue please provide some info like:
* what minecraft and mod version are you running
* what did you do before the crash/ problem
* steps to reproduce
* the whole latest.log file or better if present the whole debug.log file
* if the game crashes: the whole crash report

I thank you in advance.