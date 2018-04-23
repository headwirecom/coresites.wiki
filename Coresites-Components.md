Coresites components were built using the AEM style system to quickly create great looking functional landing pages by composing your content inside resize-able, nestable, layout containers and full width blocks. No technical knowledge required!

Coresites Block
===============
A full width component embedding a 12 column grid for quickly realizing stacking block style layouts.
### Dialog Options
- Id - *Add a custom ID to the wrapping element, useful for in page navigation*
- Background Type - *Control the background of your block (Image, Video, Gradient, Color, Transparent)*
- Full Width  - *Quickly switch content between full width and restricted width*
- Top Padding/Bottom Padding
### Style Options
- Color Scheme - *Change the color scheme for your block between dark and light*
- Position - *Allows fixed/sticky blocks that stick to the top of the window, for use with navigation bars*
- Drop Shadow

Layout Container
================
The core AEM layout container with a 12 column grid.
### Style Options
- Grid Gutters - *Add space between your grid columns*
- Vertical Alignment - *Several options for vertically aligning content **note: doesn't yet play well with AEM authoring UI but functions well on published pages***
- Border
- Padding

Text
===============
The core AEM text component with added style options, can be edited using a rich text editor.
### Dialog Options
- Content - *Use the rich text editor in the main dialog for fine control of your text content*
### Style Options
- Text Color - *Control text color with your theme colors, set theme colors in page properties* 
- Text Alignment
- Padding
- Border

Title
===============
The core AEM title component with added style options.
### Dialog Options
- Title
- Type / Size - *Switch between different heading sizes*
### Style Options
- Text Color - *Control text color with your theme colors, set theme colors in page properties* 
- Text Alignment

Image
===============
The core AEM image component for embedding images.

Video
===============
Embed a video in the page
### Dialog Options
- Video Source

Vector Graphic
===============
Configure or drop a SVG vector graphic onto the page
### Dialog Options
- Width / Height - *Control the exact height and width of your vector separately from the grid*

List
===============
Generate a list using several options
### Dialog Options
- Build List Using - *Choose an option to generate a list*
  - Child Pages
    - Parent Page
    - Child Depth
  - Fixed list
  - Search
    - Search Query
    - Search In
  - Tags
    - Parent Page
    - Tags
    - Match
  - Fields
- Order By
- Sort Order
- Max Items
- Link Items
- Show Description
- Show Date

Button
===============
A simple link button
### Dialog Options
- Text
- Link
### Style Options
- Color - *Control text color with your theme colors, set theme colors in page properties* 
- Corner Style - *Choose a soft or rounded button, defaults to 90 degree corners*
- Border

Carousel
===============
Generate a carousel using a list component, manually choose carousel items by using the Build List Using > Fields option.
### Dialog Options
- Build List Using
  - Child Pages
    - Parent Page
    - Child Depth
  - Fixed list
  - Search
    - Search Query
    - Search In
  - Tags
    - Parent Page
    - Tags
    - Match
  - Fields - *Manually choose the content for the carousel items*
- Order By
- Sort Order
- Max Items
- Link Items
- Show Description
- Show Date

Accordion
===============
A component for showing/hiding information with rich text content
### Dialog Options
- Title
- Text
- Toggle Mode - *Switch between accordion/toggle modes*

Tabs
===============
A component for showing/hiding information in multiple tabs with rich text content
### Dialog Options
- Title
- Text

Navigation
===============
### Dialog Options
- Navigation Root
- Exclude Navigation Root
- Collect All Child Pages
  - Navigation Depth Structure

Form Container
===============
A container for containing form elements that can submit data to the server
### Dialog Options
- Action Type - *Choose the action you want the form submission to produce*
  - Mail
    - Subject
    - From
    - To
    - CC
  - Store Content
    - Content Path - *The location to store the nodes submitted by the form*
  - Submit Order
  - Update Order
- Thank You Page - *Choose a page to redirect to after form submission*

### Style Options
- Theme
- Padding
- Rounded Corners


Form Hidden
===============
Set hidden name/value on the form
### Dialog Options
- Name
- Value
- Identifier

Form Options
===============
### Dialog Options
- Type - *Choose an options type, Checkboxes, Radio buttons, Drop-down, Multi-select drop-down
- Title
- Name
- Source
- Option Entries
- Help Message

Form Button
===============
### Dialog Options
- Type - *Choose a regular button or a submit button*
- Title
- Name
- Value
### Style Options
- Color - *Control text color with your theme colors, set theme colors in page properties* 
- Corner Style - *Choose a soft or rounded button, defaults to 90 degree corners*
- Border

Form Text
===============
A form text input field
### Dialog Options
- Constraint - *Choose the type data that will be put into the text field*
- Text Lines
- Label
- Hide Label
- Element Name - *The name of the field which is submitted with the form data*
- Value
- Help Message
- Display help message as placeholder
- Constraint Message
- Required
- Make read only