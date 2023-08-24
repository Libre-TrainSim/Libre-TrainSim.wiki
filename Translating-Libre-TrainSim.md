## What can be translated:
- Trains
- Tracks
- Libre TrainSim itself (Main-Menu, In-game Messages...)

## How to translate:
### Preparation:
- A .csv Editor is highly recommended (Microsoft Excel/Office won't work!): https://www.libreoffice.org/download/download/
- Get the newest Libre TrainSim Sources: https://github.com/Libre-TrainSim/Libre-TrainSim/archive/master.zip
- Download the Godot Engine (Standard-Version): https://godotengine.org/download
- Extract both files
- Start the Godot, and scan in the master folder
- Godot should have find Libre TrainSim. Double click it, to start the project.
- Press 'F5' to run Libre TrainSim
- Great!

### Translate:
The translation is handled in .csv files, which are stored in `/src/Trains`, and in `/src/Translations`. To edit a .csv file, open it with your csv Editor (Libre Office).

The Import/Export settings should be: UTF8, Separator: `,`, String-Separator: `"` *(Libre Office default settings are fine)*

For your case it would be okay, if you delete every column except 'A' and 'B' (`keys`, and `en`). So in the end it will look like this:

![1](https://raw.githubusercontent.com/Libre-TrainSim/Libre-TrainSim/master/Documentation/Images/TranslatingLibreTrainSim/1.png)

Insert in the first line your language code. You can find supported ones here: https://docs.godotengine.org/en/stable/tutorials/i18n/locales.html#doc-locales **Please use the codes without `_`.**

The rest is self explaining. `\n` is the code for a new line. `\t` is the code for tabulator.

If Libre Office asks, in which format it should save the file, select `.csv`.

### Testing
- Save the file
- Open GoDot Engine with Libre TrainSim Project.
- Press 'F5'. No further settings required, Libre TrainSim scans automatically for new languages. 
- Possibly you have to set the language in the Settings.

## Upload Translation:
Create a new issue with Title like: `Language Submission (Your submitted Language)` or `Language Update Submission (Your updated Language)` and attach your edited .csv files to it. 

https://github.com/Libre-TrainSim/Libre-TrainSim/issues/new

**Thank you very much!**