# Pixelbox Game Engine

When you start up Pixelbox for the first time, a screen pops up where you can see 'New' and 'Open' buttons.

The area below those contains the list of projects you created. It will be blank for now.

To create a new project, click 'New'. You'll be sent to a new screen where you can name your project and choose the location for it. I recommend making a new folder to store all of your projects. Each newly created project will be stored in their own folder at this location, so you don't need to manually create folders for each project.

When you're done, click 'Create Project' and it will open up a default project.

You can import projects using 'Open', choose the `.pixelbox` file when importing.

## Default Pixelbox Project

5 windows are displayed:

- assets
- tile brush
- map
- tilesheet
- palette

### Assets

This is the folder where your maps, tilesheet, and color palette are stored.

maps.json

- right click to create a new folder / map
  - default folder names are `dir + number`
  - default map names are `untitled`
  - right click subsequent folders created to rename them, or add new maps

map

- click the map to display it in the map window, this will be your current working map
- note: you can't rename maps here, do it in map window
- right click to:
  - edit map: display it in map window
  - load to map clipboard
  - duplicate map
  - copy map path
  - delete map

There is a default tilesheet and color palette for you to try creating a project straight away!

palette.png

- this is the color palette displayed in the palette window
- format should be 1x1 pixel colors in a grid
  - TODO: needs testing for unique colors, how many colors can be added

tilesheet.png

- this will be displayed in tilesheet
- max 128x128 pixel size
  - the default size is 8x8 sprites, this can be changed in settings
- TODO: there can be multiple tilesheets
