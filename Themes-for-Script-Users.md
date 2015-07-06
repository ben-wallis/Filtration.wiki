To use Themes in Filtration you first need a filter script that supports Themes. This should be noted by the script creator. For more information on how to enable a script for Themes see the  [Themes for Script Creators](https://github.com/ben-wallis/Filtration/wiki/Themes-for-Script-Creators) wiki page.

## Applying a Theme

Warning - Once a theme has been applied to a script and the script has been saved, it cannot be undone. It is advisable to take backups of existing scripts before applying themes to them.

Themes are saved in .filtertheme files, to apply a .filtertheme file to a script load the script in Filtration then click the Apply Theme button on the ribbon:

![Apply Theme Button](http://i.imgur.com/hPLeC9W.png)

This will then prompt you to select the Theme file. The theme is then loaded and all of the colours with with Theme Component Tags are replaced as per the definition in the theme file. If there are any Theme Components that exist in the theme file but don't exist in the script, a warning is displayed to advise that the theme file may not be valid for the current script.

![Invalid Theme Dialog](http://i.imgur.com/SHP15eq.png)

## Creating a Theme

If the Create Theme button in Filtration is clicked when a script that supports Themes is open, the a new Theme will be created in the Theme Editor, with the default colours for each theme tag (loaded from the Master Theme). Note that in the below screenshot the "Usages: 0" text on each Theme Component should not be visible (it should only show when editing a Master Theme). This will be fixed in the next release.

![Theme Editor](http://i.imgur.com/FJWJknO.png)

### Using the Theme Editor

In the theme editor, new colours can be assigned to each of the Theme Components. The new theme can be saved (from the same Save/Save As menu items used to save scripts) as a .filtertheme file, and shared with other users. 