# HexMap Maker

## OVERVIEW

This system allows users to create custom sized hex grid maps with full color support and a tagging catalog.

## System Menu

### **1. Appearance**
This allows users to enable and disable Dark or Light modes

### **2. Navigation**
This option holds button to the other systems in the project

### **3. Grid Size**
This allows the user to set how many grids across and lengthwise, width = 20 means 20 hexes horizontal, and height = 20 means 20 hexes vertical

### **4. Hex Size**
This allows the user to set in pixels how large each Hex in the grid is

### **5. Hex Orientation**
This allows user to decide what orientation the hexes are in at the top, either the point of 2 edges or the flat side of one edge

### **6. Background**
This allows users to set a solid background color, or import an image to use as the background.

**Stretch to Fit** - When checked (default), the imported image stretches to fill the entire viewport. When unchecked, the image is imported at its actual pixel dimensions. If the image is larger than the current grid, the user is prompted to resize the grid to fit (with a warning to save first).

**Image Position Controls** - When an image is imported without Stretch to Fit, arrow buttons (Up, Down, Left, Right) appear to move the image around the canvas. A step size input (1–100px, default 10) controls how many pixels each button click moves the image. A center reset button returns the image to position 0,0.

### **7. Save/Load**
This allows the user to save their map and all its contents and settings to a .json file, and also load in a .json file to continue building their map.

## Tools Menu

### **1. Hex Fill Color**
This tool allows the user to set a custom color to fill hexes with - Left click on any hex to fill it with the set color, Click and drag to fill hexes that the mouse moves over. Click on the square color picker box to open the color picker menu, RGB, HEX, and HSL are available. 

Palette subsystem - With this the user can set a color in the color picker and click the + button to add the color to the current Palette with a name for future use. Palette's can also be saved and imported.

### **2. Free Hand Drawing**
This tool allows user to use their mouse to draw on the canvas, the user can specify the color, and thickness of the line. Enabling the Drawing tool means that when the user presses the right mouse button the drawing action starts, to end drawing click the Disable Drawing button. 

### **3. Border Tool**
This tool allows users to add a border on any edge of the hex, and they can specify the thickness and color of the border. Click the enable border tool button to start adding borders to the map, and disable border tool when you are done.

Palette subsystem - With this the user can set a color in the color picker and click the + button to add the color to the current Palette with a name for future use. Palette's can also be saved and imported. Thickness of the border is not saved in the palette.

### **4. Icons**
This tool allows a user to import images to be placed on the map, Images can be resized as wished. Imported icons will be added to the icon library so they can be used again by the user

### **5. Patterns**
This tool allows the user to add SVG pattern overlays to hexes. Click the + button to open the Pattern Editor dialog where you can paste SVG code and name the pattern. Patterns appear in the Pattern Library (max 20). Click a pattern to select it, then click any hex to apply it. The pattern SVG is rendered on a layer between the hex fill color and the drawing canvas. Patterns can be saved and imported as JSON files.

### **6. Stamps**
This tool allows the user to place SVG stamp icons on hexes. Click "Import Set" to load a stamp set JSON file (such as Default_Hex_Icon_Set.json with 55 terrain/feature stamps, max 80 stamps). Stamps appear in the Stamp Library. Click a stamp to select it, then click any hex to place it. Double-click a stamp or click its name to open the Stamp Editor where you can customize color variables (e.g. tree trunk color, canopy shades), name, SVG code, and scale. Changes to a stamp's colors update all placed instances of that stamp. Stamps can be saved as JSON and cleared from the library.

### **7. RNG**
This tool allows the user to create **R**andom **N**umber **G**enerators RNG. The user can name the RNG, set the Minimum, and Maximum for it. for a D6 dice the minimum would be 1 and the Maximum would be 6, for a D20 the minimum would be 1 and the maximum would be 20. clicking the green RNG button will run the RNG and give you the random number between the Minimum and Maximum. RNGs can be linked together so the user will only have to click one RNG button in the linked RNGs to have them all run at the same time. RNGs can be saved and imported for later use.

### **8. Tag Catalog**
This tool opens the Tag Catalog menu. Her the user can find their added tagged hexes with their meta tags available to search and notes for each tag.

Search System & Meta Tags - When creating a Tag the user can add in Meta Tags, these are used in conjunction with the search feature to find tags easier. Example of Meta Tags: Level;1 <- This tag represents that this hex is on level 1. Tags are built like this <Meta Tag Name>;<Value in Meta Tag>. The user can create any number of Meta Tags to categorize their hexes.
To search open the Tag Catalog window and in the search box you can search for either the Meta Tag Name, The Meta Tag Value, or combine the search with <Meta Tag Name> +<Meta Tag Value> IE: Level +1.

Tagging Subsystem - Tag Catalog works in conjunction with the user right clicking on a hex and selecting **_Add Tag_**. The user will add a _**Short Display name**_, this should be short as it will display inside the hex, normally 3 or so characters will fit inside a hex. _**Name**_ will be the name of the tag and what is displayed in the tag catalog. _**Meta Tags**_ Meta Tags can be added here use the <Mata Tag Name>;<Meta Tag Value> convention IE: Level;1 and if you want to add another Meta tag just add a comma after the value Level;1,Loot;Common,Enemy;Goblin <- This adds 3 Meta Tags Level, Loot, and Enemy. _**Notes**_ this is will add notes viewable inside the Tag Catalog menu.

### **9. Right Click Features**
Right clicking inside of a Hex will allow the user to: 
Clear Hex - remove color fill and Tag
Clear Fill - Remove color only
Remove Pattern/Stamp - Remove any pattern or stamp overlay on the hex (only visible when hex has one)
Add Tag - Add a tag to the hex
Clear Tag - Remove a Tag on the hex
Edit Tag - Edit an existing tag on the hex