This section of the changelog includes all updates up to and including Open Demo v1.1.1. Each future update will include its own changelog page.
Changes are listed top to bottom from oldest to newest.
***

### Open Demo v1.0
- Permanently removed all lockout features (keys modal prompt, sending+applying keys, etc)
- Permanently removed overscan scaling (obsolete)
- Updated control panel so you no longer have to scroll
- Refreshing the backdrop is now more reliable

### Open Demo v1.0.1
- Temporarily disabled the 'about page' button

### Open Demo v1.0.2
- Increased clock/date font size
- Added a new 'about page' modal (click the "i" button on the timeDate box)

### Open Demo v1.0.3
- Added dark mode to shelf collapse toggle
- Revised open/closed shelf states
- Improved animation when opening/closing shelf
- Revised "Open Access" name to "Open Demo" in the "about" modal

### Open Demo v1.0.4
This update finalizes the wallCard style making it much more visible when the shelf is open.

### Open Demo v1.0.5
The changes in the next few releases likely won't be super eventful. as I'm getting ready for public release. Lots of bug fixes, performance and stability improvements, and generally finalizing the UI!

Here's some of what's new:
- Begin finalizing control panel UI
   - Finalized show/hide animation
   - Colors are consistent; need to fix contrast
   - Expand toggle is now in a fixed position
   - Fixed grabber on touch
- Further refined shelf:
   - Hide expand/collapse button when mouse is outside
   - Hide shelfLabel when mouse is outside
   - Reduced overall animation stutter
   - Fixed stutter when opening/closing shelf
   - Fixed stutter when changing shelf position

### Open Demo v1.1.0
- More final touches on control panel:
   - New sections for indicating settings
   - New Shelf alignment section
   - New Testing options section
   - Added section headers
   - Changed to slide up/down animations
- New Compact Mode (Testing options)!
   - Compact mode shrinks cards down to an icon-size.
- Moved to single-class light-mode styles
- New: Open current backdrop in new tab! Hover over the wallpaper card, and select the plus (+)!

### Open Demo v1.1.1
Control Panel:
- Contrast fixes
- Shelf alignment now reflects state on pageload
- Moved code to separate file
Structure:
- Attempt to fix Favicon caching bug