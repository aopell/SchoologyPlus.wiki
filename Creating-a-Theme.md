**Contents**
- [Introduction](#Introduction)
- [Name](#Name)
- [Color](#Color)
  - [Hue](#Hue)
  - [Custom Colors](#Custom-Colors)
- [Logo](#Logo)
- [Cursor](#Cursor)
- [Icons](#Icons)
  - [How Custom Icons Work](#How-Custom-Icons-Work)
  - [Creating a Custom Icon Set](#Creating-a-Custom-Icon-Set)

### Introduction

Welcome to the Schoology Plus theme editor! You can create your own themes to style the Schoology interface to your liking. Custom themes have many features, all of which are outlined below. To get started, follow these simple steps:

**How to create your own theme:**

1. Open the theme editor (See [Accessing the Theme Editor](Accessing-the-Theme-Editor))
2. Click the ![add](https://material.io/tools/icons/static/icons/baseline-add-24px.svg) "Create Theme" button. You are now in "edit mode".
3. Modify the different options in the "Properties" section. More information on each one is listed below.
4. When you're satisfied with the theme, click ![save](https://material.io/tools/icons/static/icons/baseline-save-24px.svg) "Save Theme" or ![check](https://material.io/tools/icons/static/icons/baseline-check-24px.svg) "Save and Apply"

If you want to discard all changes to your theme, click the ![discard](https://material.io/tools/icons/static/icons/baseline-settings_backup_restore-24px.svg) "Discard Changes" button.

![Video Tutorial](https://i.imgur.com/ZFObjaj.gif)

### Name

Every theme is **required** to have a name at least one character in length. The name of your theme is used for display and identification purposes only. Make it short and simple while still capturing the main features of your theme.

### Color
There are two methods of setting the colors of the Schoology interface in your custom theme:
#### Hue

Pick a color hue if you want an interface with a simple set of similar colors. A hue is a number from 1 to 360 from the HSL (Hue-Saturation-Lightness) method of defining colors. The saturation and lightness values are fixed for each of the interface elements.

**To set a color hue:**

1. Make sure the "Color Hue" button is selected under "Color"
2. Drag the slider to pick the color hue you like best

> The default value for Color Hue is 210, which is used by the default "Schoology Plus" theme.

#### Custom Colors

Use the custom colors setting to get more control over the colors of individual interface elements. You can set four different colors with this setting.

**To set custom colors:**

1. Make sure the "Custom Colors" button is selected under "Color"
2. Use the color selectors to select the following four interface colors:
    - Primary Color
        - This is the main interface color, used for the  navigation bar and as the primary color for buttons and dialog boxes
        - *This color should be dark enough that white text is visible on top of it*
    - Background Color
        - This color is the background of the settings dropdown button on the navigation bar, next to your name in the upper right
    - Hover Color
        - This color is the background of buttons and other interactive links when you hover over them, and the border color of the settings dropdown button on the navigation bar next to your name in the upper right
        - *This color should also be dark enough that white text is visible on top of it*
    - Border Color
        - This color is the border color for buttons

Use the theme preview on the right side of the theme editor to see how changing each color affects the interface. 

![Custom Colors Example](https://i.imgur.com/xRv8FN2.png)

### Logo

The logo is the image that is displayed in the upper left corner of the interface.

> The default value for Logo is Schoology Logo, which is used in the default "Schoology Plus" theme

There are three possible options for the logo:

|Option|Preview|
|------|-------|
|Schoology Logo|![Schoology logo](https://i.imgur.com/y64kiCY.png)|
|LAUSD Logo|![LAUSD logo](https://imgur.com/Mm7FXhD.png)|
|Custom Image|See Below|
> **NOTE:** The "Schoology Logo" image has a transparent background, while the "LAUSD Logo" image has an orange background as shown above.


You can use your own custom image for your theme's logo. However, there are some restrictions. The image must have a size of exactly **160 pixels by 36 pixels**. If the image is a different size it may cause display issues.

**Using a custom image for your theme's logo:**

1. Select the "Custom Image" option for logo
2. Enter a direct link to the image in the "Logo Image URL" textbox
3. Make sure your logo looks good in the preview pane!

*An example of a (really ugly) custom logo:*

![Custom Logo](https://i.imgur.com/mtyAB19.png)

### Cursor
You can set a custom image to replace your cursor when using your theme. The only restriction is that your image must be less than **128 pixels by 128 pixels**, otherwise your browser won't display it. In practice, you probably don't want any image larger than 32x32, and even that is still rather large for a mouse cursor.

> **NOTE:** The custom cursor only replaces the default cursor (the one that looks like an arrow). The "pointer" that appears when you hover over links and other types of cursors are unaffected by this setting.

**To use a custom cursor:**

1. Enter a direct link to an image in the "Cursor Image URL" textbox under "Cursor"
2. Make sure your cursor looks good in the preview pane!

*The "Toy" theme uses a custom cursor*
![Custom Cursor](https://i.imgur.com/8nRZR9q.gif)

### Icons

> **NOTE:** Icons are an ***advanced feature*** that makes use of Regular Expressions (RegEx). If you don't know how regular expressions work, this feature may not be easy to understand. To learn more about regular expressions, visit [Wikipedia](https://en.wikipedia.org/wiki/Regular_expression) or [this tutorial site](https://www.regular-expressions.info/quickstart.html).

Custom course icons are powerful feature of Schoology Plus themes, but are also the most complicated feature. Let's go over how they work.

#### How Custom Icons Work
Custom course icons are defined as a regular expression and an associated icon image. If a course name matches a regular expression, the associated icon image will be used.

When choosing the icon to display for a given course, Schoology Plus takes the following steps:

1. Schoology Plus attempts to match a full course title (ignoring nicknames set by the user) to the icons defined in the current theme
    - The regular expressions are checked **in order** from top to bottom
    - If at any point the regular expression matches the course title, the icon associated with that regular expression is used as the course icon
    - For this reason, you should use as strict of a regular expression as possible
2. If no match was found in the currently selected theme, Schoology Plus will attempt to match the course title to the default icon set

#### Creating a Custom Icon Set
**To create a single custom icon:**

1. Enter edit mode (see [Introduction](#Introduction) for a new theme or [Editing a Theme](Editing-a-Theme) for existing themes)
2. Select the "THEME ICONS" tab in the preview pane
3. Click the ![add](https://material.io/tools/icons/static/icons/baseline-add-24px.svg) "Add New" button on the right side
4. Enter a regular expression into the box labeled "Class Name Pattern" in the "Class Name Regular Expression" column
5. Enter a direct image link into the "Icon URL" box
6. If done correctly, a preview of your icon should appear to the right of the URL in the "Icon" column

![Video Tutorial](https://i.imgur.com/eJxjtAB.gif)

**To create more icons:**

Repeat steps 1-6 above

**To re-order icons:**

Click the ![arrow up](https://material.io/tools/icons/static/icons/baseline-arrow_upward-24px.svg) "Move Up" button to move a row upwards.

Click the ![arrow down](https://material.io/tools/icons/static/icons/baseline-arrow_downward-24px.svg) "Move Down" button to move a row downwards.

> **REMEMBER:** Regular expressions are matched *in order* from top to bottom

![Video Tutorial](https://i.imgur.com/tgzTiKy.gif)

**To delete an icon:**

Click the ![delete](https://material.io/tools/icons/static/icons/baseline-delete-24px.svg) "Delete" button to delete that row.

![Video Tutorial](https://i.imgur.com/gxgvly6.gif)

**To create a default icon:**

Create an icon with the regular expression `.` (a single period) and move it to the bottom of the list. This regular expression will match any class name, and since it's at the bottom of the list, all other icons will be tried before it. This will also prevent Schoology Plus from using the default icon set.