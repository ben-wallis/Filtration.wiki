Filtration supports Themes for filter scripts - these are very simple to define. The basic premise of Filter Themes is that the creator of the script defines block items (SetBackgroundColor, SetBorderColor or SetTextColor) that should be linked for the purpose of themes. This is achieved by adding a "theme component tag" comment to the end of the Block Item:

`SetBackgroundColor 255 0 255 # Rare Items Background`

When multiple Blocks containing SetBackgroundColor Block Items with the `# Rare Items Background` theme component tag are added, they become linked for the purpose of applying themes. 

If the Create Theme button in Filtration is clicked when a script that supports Themes is open, the a new Theme will be created in the Theme Editor, with default colours for each theme tag. If a theme component tag has multiple colours defined within a script - which it shouldn't - the colour assigned to the first occurrence of the  tag is used.

![Theme Editor](http://i.imgur.com/wIZNqEw.png)

## Using the Theme Editor

In the theme editor, new colours can be assigned to each of the Theme Components. The new theme can be saved (from the same Save/Save As menu items used to save scripts) as a .filtertheme file, and shared with other users. 

## Applying a Theme

Once a theme has been created and saved it can be applied to a script by clicking the Apply Theme button under the Script Tools menu, which will prompt for the location of the .filtertheme file to apply.

Warning - Once a theme has been applied to a script and the script has been saved, it cannot be undone. It is advisable to take backups of existing scripts before applying themes to them.

![Theme Buttons](http://i.imgur.com/MnGBpDv.png)

This theme is then loaded and all of the colours with with Theme Component Tags are replaced as per the definition in the theme file. If there are any Theme Components that exist in the theme file but don't exist in the script, a warning is displayed to advise that the theme file may not be valid for the current script.

![Invalid Theme Dialog](http://i.imgur.com/SHP15eq.png)