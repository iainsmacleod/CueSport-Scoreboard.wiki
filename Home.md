# Overview
This is an overlay designed for cue sports, in particular pool where there are rack based results, however the overlay could be used for darts or any other competitive game with simple scoring.

If you would like to donate for my efforts and your usage, it would be appreciated, but not necessary:

[buymeacoffee.com/iainmacleod](https://www.buymeacoffee.com/iainmacleod)

# The overlay includes:
* The ability to define two players, and associate a color gradient background with their name
* Optional shot clock and extensions UI components
* Player logos
* Sponsor/Image slideshow, supporting up to 3 images
* Player indicator (to show who is at the table, or who's currently playing)
* Win animations for various game types (based on game type selection)
* Included ball tracker for various game types
* Ability for multiple table/instance tracking
## Single Instance:
![one_table](https://github.com/user-attachments/assets/96365029-2cc0-4e21-aaf8-7dc3acea437e)

## Multiple Instances:
![two_tables](https://github.com/user-attachments/assets/495fbe84-43e3-4fd1-a702-b7224ba2bdd3)

To modify the overlay the user will leverage a local browser interface in OBS for control (one for each instance).

# Control support:
* Overlay display sizes (small, medium, large)
* Control panel theme options (match OBS themes)
* Enabling/Disabling Players/Teams
* Player/Team Scoring
* Player/Team color choices
* Player logo support (with custom naming capability)
* Enabling/Disabling Shot Clock
* Clock and Extension controls and display
* Displaying additional Game and Info panel
* Custom/Sponsor logo slideshow
* Player indicator toggle
* Collapsible configuration sections
* Select cue-ball game type
* Enable/Disable win animations
* Ball tracker enable/disable

# Installation Guide
1. Extract the downloaded zip file to the directory of your choosing e.g. home/username/obs-plugins, just make sure you know where to find it again.
2. Click on the Docks Menu from the top menu bar of OBS and select "Custom Browser Docks".
3. Type a name (CueSport-Scoreboard) in the "Dock Name" box, and input the full path to "control_panel.html" in the URL box e.g., c:\users\yourname\desktop\Cuesport-Scoreboard\control_panel.html.
4. This forms the control panel for the overlay that will be implemented later, as a browser under sources.
5. (Optional) If you are going to use multiple instances in a single stream make sure to add a query at the end of the URL e.g., ?instance=table1 (as seen in the image below, only needed when using multiple instances)
![dock_sources](https://github.com/user-attachments/assets/c3e4009a-41e4-4d74-b41d-a367ccc1592b)

6. Click "Close"

7. Select the scene you want the scoreboard to display and add a "Browser Source" -> "Create New" -> give it a name. click OK.
8. Input the full path to "browser_source.html" in the URL box e.g., c:\users\yourname\obs-plugins\Cuesport-Scoreboard\browser_source.html"). Again, if using multiple instances, add ?instance=game4 at he end of the URL definition (as seen in the image)
![browser_source](https://github.com/user-attachments/assets/38b7162e-4d63-479f-91bb-cfa102d49df9)

9. Set Width to 1920 and Height to 1080.
10. Click OK.
11. You now have a control panel and associated browser overlay, or multiple if you choose to use instances.
12. In the event you need to clear the locally stored data, utilize the reset data button for an instance or all instances.
![reset_data](https://github.com/user-attachments/assets/136625db-4b5d-4dcd-8d02-71140c90f084)

# Extended Features Notes

Ability to reposition elements within the space: scoreboard, logo slideshow, and game information. Select source, choose interact, and move to your desired location. Refresh page or change size to return to default locations.

![interact](https://github.com/user-attachments/assets/10556a5f-718b-4916-8060-2e4ae7acfbbb)

Ability to use custom win animations, specific to cue-ball games (8,9, and 10-ball, default is 8-ball).

![animation](https://github.com/user-attachments/assets/80784fcd-2513-46d8-9343-05fd3f1f981c)

Collapsible sections of the control panel to save on UI real-estate.

![collapsible_sections](https://github.com/user-attachments/assets/1e106b3d-fef3-4f9d-82f7-fac94284b6c3)

Ball tracker that displays appropriate balls based on game type chosen, and allows for vertical or horizontal display.

![ball_tracker](https://github.com/user-attachments/assets/45ed3af6-f689-473d-b32b-3e0d9bec0741)
