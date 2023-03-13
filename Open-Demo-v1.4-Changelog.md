Version 1.4 of PlusUI adds a handful of smaller features, new cards, and enables access to the new cardDeck, which will allow users to store cards and add new ones. Additionally, more elements will animate on interaction, and the user can now set a name for the site to greet them with.

## Open Demo v1.4.0

### topChrome

- Control Center:
    - Toggles now have a faint border for better visibility
    - Removed refresh page button
    - Restructured the “Personalize” section
    - Added “About You” section
    - ********(New)******** You can now choose to automatically match the system’s theme
    Click the “Theme” button to toggle between “Light”, “Dark”, and “Auto” modes
- timeDate Panel:
    - Now periodically switches between a greeting and the date
    - User can set their name in Control Center
- aboutMe
    - Refreshed design
    - Close button now matches across modals

### Cards

- The currently selected card’s border now pulses
- For Devs:
    - Cards can now have context menu options by including them in the hidden ‘cardOptions’ div of the card
    - Parallax is now enabled with a data attribute
- New cards:
    - ******************************Windows Insider******************************
    See the latest Windows Insider build and hover to see it’s branch!
    - **To-Do/Checklist**
    Add items and check them off to remove them!
- Card-specific changes:
    - **snowDebugCard** now resizes properly
    - **clockCard** is now rounded (circleCard)
    - **emojiLocaleCard** has now been reverted to it’s original state

### Experiments

**Codename: Rolodex (”cardDeck”)**

- Redesigned header
- Friendly-name is now “cardDeck”
- Now opened from wallCard (”Cards +” button)
- “Stock” section is now “Available Cards”
- Added a small beta warning at the bottom
- Temporarily removed dev section (will return in later update)

**********(New) Custom Backdrop Image**********

- Upload an image to set it as the background
- Name of image shows on wallCard

### Misc

- Made nearly all clickable elements animate on interaction

***

## Open Demo v1.4b/c
- Hotfixes for theme sync bug