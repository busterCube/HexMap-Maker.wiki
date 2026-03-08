# Dashboard

## OVERVIEW

This system is a general-purpose visual dashboard and sheet builder. Users can place and arrange UI elements on a free-form canvas to create character sheets, trackers, custom forms, and interactive layouts. It includes a block/visual programming Event/Action system that allows buttons to trigger sequences of logic when clicked.

## System Menu

### **1. Appearance**
This allows the user to set the canvas size (width and height in pixels) to define the working area of the dashboard.

### **2. Grid**
This allows the user to enable or disable a grid overlay on the canvas. Options include Show Grid, Snap to Grid, and Grid Size (in pixels). When Snap to Grid is enabled, elements will align to the grid when placed or moved.

### **3. Background**
This allows users to set a solid background color, or import an image to use as the background. The background image will be stretched to fill the canvas area. Users can also clear the background image.

### **4. Save / Load**
This allows the user to save the dashboard and all its contents, settings, and element positions to a .json file, and also load in a .json file to continue building their dashboard.

## Tools Menu

### **1. Drawing Tool**
This tool allows the user to free-hand draw on the canvas using their mouse. The user can specify the color and thickness of the line. Enable Drawing to start drawing with left-click and drag. An Eraser mode is also available to remove drawn lines. A Clear All Drawing button removes all free-hand drawings from the canvas.

### **2. TextBox Tool**
This tool allows the user to place editable text boxes on the canvas. The user can set the font size, text color, and frame opacity (0–100%). Click on the canvas to place a text box. Right-click a text box to access: Rename, Edit Text, Lock, Copy, Delete Text.

### **3. Frame Tool**
This tool allows the user to place rectangular frames on the canvas to organize and group content visually. The user can set: Title text, Title size, Title placement (Left, Center, Right), Title color, Border thickness, Border color, Background color, and Background opacity. Right-click a frame to access: Edit Title, Lock Frame, Bring to Front, Send to Back, Copy, Delete Frame.

### **4. Number Entry Tool**
This tool places a number input box on the canvas. The user can set: Default value, Min value, Max value, Font size, Text color, Background color, Bold, and Italic. Number entries can be targeted by the Event/Action system. Right-click a number entry to access: Rename, Edit Value, Lock, Copy, Delete.

### **5. Label Tool**
This tool places a text label/heading on the canvas. The user can set: Font size, Color, Letter spacing, Bold, Italic, and Underlined. Right-click a label to access: Rename, Edit Label, Lock, Copy, Delete Label.

### **6. Button Tool**
This tool places a clickable button on the canvas. The user can set: Button text, Font size, Text color, Button color, Bold, and Italic. Buttons are the trigger for the Event/Action system — right-click a button and select Edit Actions to open the block/visual programming editor. Right-click a button to access: Edit Text, Edit Actions, Lock, Copy, Delete Button.

### **7. Checkbox Tool**
This tool places a checkbox element on the canvas. The user can set: Label text, Font size, Text color, Box size, Check color, and Default Checked state. Right-click a checkbox to access: Rename, Edit Label, Lock, Copy, Delete Checkbox.

### **8. Slider Tool**
This tool places a slider element on the canvas. The user can set: Orientation (Horizontal or Vertical), Base Min, Base Max, Over Max (optional extended range), Under Min (optional extended range), Show Number Box, Number Placement (Bottom, Top, Right, Left), Base Color, Over Max Color, Under Min Color, Thumb Color, Label Color, and Font Size. Right-click a slider to access: Rename, Lock, Copy, Delete Slider.

### **9. Table Tool**
This tool places a data table on the canvas. The user can set: Title, Rows, Columns, Alternate Row Colors toggle, Title Color, Header BG Color, Text Color, Background Color, Alternate Row Color, Border Size, Border Color, Font Size, Bold, Italic, and Import from CSV. Double-click cells to edit their content. Right-click a table to access: Rename, Add Row, Add Column, Delete Row, Delete Column, Lock, Copy, Delete Table.

### **10. List Box Tool**
This tool places an interactive item list on the canvas. The user can set: Title, Title Size, Title Color, Font Size, Text Color, Background Color, Button Color, Border Size, Border Color, Bold, and Italic. Items can be added by typing and clicking the + button. Right-click items within the list to access: Add (+1), Remove (-1), Set Amount, Delete Item. Right-click the list box itself to access: Edit Title, Lock, Copy, Delete List Box.

### **11. Image Tool**
This tool allows the user to import images (up to 40) into an Image Library and place them on the canvas. Click + to add images, enable placement mode, select an image from the library, then click on the canvas to place it. Right-click a placed image to access: Rotate 90°, Lock Image, Bring to Front, Send to Back, Delete Image.

### **12. Custom Widgets**
This tool allows users to save groups of elements as reusable widgets. Drag-select multiple elements on the canvas to group them, then right-click the selection to Copy Group, Save as Widget, or Deselect. Widgets can be imported from .json files and placed on the canvas. The selection context menu provides: Copy Group, Save as Widget, Deselect.

### **13. RNG**
This tool allows the user to create **R**andom **N**umber **G**enerators. The user can name the RNG, set the Minimum and Maximum values. Clicking the green RNG button will generate a random number between the Minimum and Maximum. RNGs can be linked together so clicking one will run all linked RNGs simultaneously.

### **14. Right Click Features (Canvas)**
Right-clicking on the empty canvas provides: Paste (to paste a previously copied element).

## Event/Action System (Block/Visual Programming)

The Event/Action system is accessed by right-clicking a Button element and selecting **Edit Actions**. This opens a modal editor with a drag-and-drop block programming interface. The left side contains the Available Actions palette organized into categories, and the right side contains the Action Sequence where blocks are arranged to run from top to bottom.

Users drag action blocks from the palette into the sequence area. Blocks can be reordered by dragging. Each block has a delete button (×) to remove it.

### Source Types
Many action blocks accept a source value. The available source types are:
- **Static Value** — A manually entered number
- **Last RNG Result** — The result from the most recently run RNG
- **Number Entry Value** — The current value of a Number Entry element on the canvas
- **Variable** — The value of a variable created during execution
- **Boolean** — A true/false value (available where applicable)

### Variable Types
Variables created with the Create Variable block support the following types:
- **Integer** — Whole numbers
- **Float** — Decimal numbers
- **String** — Text values
- **Boolean** — True or False

---

### Available Action Blocks

#### Basic Actions
| Block | Icon | Description |
|-------|------|-------------|
| **Run RNG** | 🎲 | Roll the dice using an RNG element to generate a random number. Can optionally store the result as the Last RNG Result. |
| **Add to Number** | ➕ | Add a value to a Number Entry box. Source can be static, Last RNG, Number Entry, or Variable. |
| **Subtract from Number** | ➖ | Subtract a value from a Number Entry box. Source can be static, Last RNG, Number Entry, or Variable. |
| **Set Number** | ✏️ | Set a Number Entry box to a specific value. Source can be static, Last RNG, Number Entry, or Variable. |

#### Variables
| Block | Icon | Description |
|-------|------|-------------|
| **Create Variable** | 📦 | Create a new variable with a name, type (Integer, Float, String, Boolean), and initial value. Variables exist during the execution of the button's action sequence. |
| **Set Variable** | 📝 | Set a variable to a specific value. Source can be static, Last RNG, Number Entry, Variable, or Boolean. |
| **Add to Variable** | 📈 | Add a value to an existing variable. Source can be static, Last RNG, Number Entry, or Variable. |
| **Subtract from Variable** | 📉 | Subtract a value from an existing variable. Source can be static, Last RNG, Number Entry, or Variable. |

#### Compare (IF)
| Block | Icon | Description |
|-------|------|-------------|
| **IF** | ❓ | Start a conditional block. Compares values using operators (==, !=, <, >, <=, >=). Supports multiple conditions with AND/OR logic. Left and right sides can be: Last RNG, Static, Number Entry, Variable, or Boolean. |
| **ELSE IF** | 🔀 | Check an alternate condition if the previous IF was false. Same comparison options as IF. |
| **ELSE** | ↩️ | Runs if all previous IF and ELSE IF conditions were false. |
| **END IF** | 🔚 | Marks the end of an IF / ELSE IF / ELSE block. Required to close every IF block. |

#### Loop
| Block | Icon | Description |
|-------|------|-------------|
| **Loop** | 🔁 | Repeat a set of tasks. Can loop a static number of times, until a variable meets a condition, or based on a comparison with Number Entry or another Variable. Supports loop operators (==, !=, <, >, <=, >=) and direction (until/while). |
| **Loop Exit** | ⏩ | Exit the current loop iteration early. Can optionally set a variable value when exiting. |
| **Loop End** | 🔚 | Marks the end of a Loop block. Can optionally set a variable value when the loop ends. Required to close every Loop block. |

#### Functions
| Block | Icon | Description |
|-------|------|-------------|
| **Min** | ⬇️ | Returns the lower of two values (A and B). Inputs can be Static, Last RNG, Number Entry, or Variable. Stores result in a Variable or Number Entry. |
| **Max** | ⬆️ | Returns the higher of two values (A and B). Same input/output options as Min. |
| **Rand** | 🔢 | Generate a random number between a minimum and maximum. Can store as Last RNG Result and/or in a Variable or Number Entry. |
| **Print** | 🖨️ | Display a value in the results popup. Can show a label and a value from Static, Last RNG, Number Entry, or Variable. |
| **Math** | 🧮 | Perform arithmetic on two values: Add (+), Subtract (-), Multiply (×), Divide (÷), Modulo (%). Inputs can be Static, Last RNG, Number Entry, or Variable. Stores result in a Variable or Number Entry. |
| **Sum** | ➕ | Add up to 6 values together. Each value can be Static, Last RNG, Number Entry, or Variable. Stores the total in a Variable or Number Entry. |
| **Concat** | 🔗 | Join up to 6 text or number values together into a single string. Each value can be Static, Last RNG, Number Entry, or Variable. Stores result in a Variable. |
| **Round** | 🔄 | Round a value up (Ceil) or down (Floor). Input can be Static, Last RNG, Number Entry, or Variable. Stores result in a Variable or Number Entry. |
| **ToLower** | 🔡 | Convert a variable's text value to all lowercase letters. |
| **ToUpper** | 🔠 | Convert a variable's text value to all uppercase letters. |

#### Item Lists
| Block | Icon | Description |
|-------|------|-------------|
| **Add Item to List** | 📋 | Add a new item to a List Box with an initial amount. Item name can be static text or from a Variable. |
| **Add Amount to Item** | 📈 | Increase the count of an existing item in a List Box. |
| **Remove Amount from Item** | 📉 | Decrease the count of an existing item in a List Box. |
| **Remove Item from List** | 🗑️ | Remove an item entirely from a List Box. Item name can be static text or from a Variable. |
| **Check for Item in List** | 🔍 | Check if an item exists in a List Box. Stores True or False in a Boolean variable. Item name can be static text or from a Variable. |
| **Get Item Amount** | 🔢 | Get the count of a specific item in a List Box. Item name can be from static text, a Variable, a Textbox, or a Label. Stores the amount in a Variable. |

#### Textfields
| Block | Icon | Description |
|-------|------|-------------|
| **Read** | 📖 | Read the text content from a Textbox or Label element and store it in a Variable. |
| **Write** | ✏️ | Write text to a Textbox or Label element. Value can be static text or from a Variable. |

#### Checkboxes
| Block | Icon | Description |
|-------|------|-------------|
| **Get Checkbox State** | ☑️ | Read the checked/unchecked state of a Checkbox element and store it as a Boolean (true/false) in a Variable. |
| **Set Checkbox State** | ☑️ | Set a Checkbox element to checked or unchecked. State can come from a Static Boolean (True/False) or a Variable. |

#### Sliders
| Block | Icon | Description |
|-------|------|-------------|
| **Get Slider Values** | 🎚️ | Get a slider property value (Base Min, Base Max, Over Max, or Under Min) and store it in a Variable. |
| **Set Slider Values** | 🎚️ | Set a slider property (Base Min, Base Max, Over Max, or Under Min) from a Static Value, Variable, or Number Entry. The slider is automatically refreshed to reflect the new range. The current value is clamped to the new range. |
| **Get Current Value** | 🎚️ | Get the current thumb position value of a Slider and store it in a Variable. |
| **Set Current Value** | 🎚️ | Set the current thumb position value of a Slider. Source can be Static Value, Variable, or Number Entry. The value is clamped to the slider's range and the thumb and number box are updated. |

#### Tables
| Block | Icon | Description |
|-------|------|-------------|
| **Table Lookup Row** | 📋 | Find a row in a Table by matching column value(s). Select a Table, then add one or more lookup conditions. Each condition specifies a Column to Match and a Match Value From source (Last RNG Result, Variable, Number Entry, or Static Value). Multiple conditions use AND logic — all must match. Use the **+ Add Lookup** button to add additional conditions, and the **✕** button to remove one. The matched row number is stored in a Variable (returns -1 if no match is found). Comparison is numeric when both values are numbers, otherwise string comparison. |
| **Get Table Value** | 📋 | Retrieve a cell value from a Table by row number and column. The Row Number can come from a Static Value, Variable, or Number Entry (typically the variable from a Table Lookup Row). The Column is selected from the table's column headers. The cell value is stored in a Variable. |
