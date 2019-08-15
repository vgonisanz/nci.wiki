# nci

Requirements to create easily text-based user interfaces.

# General requirements

* REQ-GEN-0000X: Every feature shall be specifier in a requirement.
* REQ-GEN-0000X: GMock will test all features covered with these requirements.
* REQ-GEN-0000X: All classes will be nci namespace.
* REQ-GEN-0000X: The whole library shall be exception free. Raise them is not allowed. If something is detected as bad value or exist a rending problem, a warning should be display.
* REQ-GEN-0000X: The library should use a best effort policy. Correct display is not guaranteed if not enough space is given or coordinates are incorrect.
* REQ-GEN-0000X: The library shall support 256 colours.
* REQ-GEN-0000X: The library shall use terminal font.
* REQ-GEN-0000X: The library shall support Unicode Characters.
* REQ-GEN-0000X: The system of reference is x = column number, y = row number. The 0 is in the left in columns case and top in the row case.
* REQ-GEN-0000X: Any element that interact with use (focusable) shall look different (or have a visual effect) when it have the focus.
* REQ-GEN-0000X: A class manager will exist to manage frames and general options.
* REQ-GEN-0000X: A class VirtualFrame is a pure virtual method, parent of all different frame types.
* REQ-GEN-0000X: A struct Point2D shall determine a x position in the screen and y position in the screen.
* REQ-GEN-0000X: A struct Size2D shall determine width (columns) and height (row)
* REQ-GEN-0000X: A enum shall determine the Text alignment with options: Left, Center and Right.


# Interfaces manager

* REQ-ISM-0000X: The manager shall draw all VirtualFrame in the whole interface.
* REQ-ISM-0000X: The manager shall store all VirtualFrames in a stack.
* REQ-ISM-0000X: The manager shall call draw in order, the high positions elements in the stack (>) will override low position elements (<).
* REQ-ISM-0000X: The manager shall call to run function for the current active Frame. This logic shall take the control of the execution until the object return the control to the manager again.

# Frames

* REQ-FRM-0000X: Any Frame shall implement virtual run function to take the control of its behaviour. The frame can let the control in own of its children. When the actions are completed, the control is returned to the caller.
* REQ-FRM-0000X: Any Frame shall overrides virtual functions to be drawn. Any special behaviour will be implemented on private functions.
* REQ-FRM-0000X: Any Frame shall contain a map with keybinding to execute an actions for each registered key.
* REQ-FRM-0000X: Any Frame object shall manage static part of the window.
* REQ-FRM-0000X: Any Frame shall draw its border if an option is True.
* REQ-FRM-0000X: Any Element drawable with a custom behaviour shall hierarchy from another Frame class.
* REQ-FRM-0000X: Class VirtualFrame shall be the parent of all Frame classes.
* REQ-FRM-0000X: Class VirtualFrame shall determine its position with a struct Point2D and a struct Size2D.
* REQ-FRM-0000X: Class VirtualFrame shall contain a draw method to draw properly the element according its coordinates.

# Text Frames

* REQ-TXT-0000X: Any TextFrame shall have an alignment option.
* REQ-TXT-0000X: Any TextFrame shall have a padding value for Top, Left, Right and Down.
* REQ-TXT-0000X: A TextFrame shall not have border.
* REQ-TXT-0000X: A text shall has an option to be editable or not.
* REQ-TXT-0000X: A text shall be display at the moment or with a delayed effect.

# Button

* REQ-BTN-0000X: A Radio button frame shall be selectable
* REQ-BTN-0000X: A button frame shall trigger an action when pushed.

# Radio Button

# Switch

# Toggle Button

# Progress Bar

# List

# Toolbar

# Popup

* REQ-PUP-0000X: A popup shall appear always in the highest position in the manager stack.
* REQ-PUP-0000X: A popup shall draw a box to limit it.
* REQ-PUP-0000X: A popup shall be drawn in the centre of the main screen.
* REQ-PUP-0000X: A popup shall be destroy when lost focus, and focus cannot change to other frame.
* REQ-PUP-0000X: A popup shall provide a way to exit, and select a button if required.
* REQ-PUP-0000X: Popup default exit key will be q.
* REQ-PUP-0000X: A popup shall contain a text field to show a text.
* REQ-PUP-0000X: A raw popup shall contain no buttons.
* REQ-PUP-0000X: A warning popup shall contain only OK button.
* REQ-PUP-0000X: A error popup shall contain OK button and cancel button.
* REQ-PUP-0000X: A help popup shall toggle using h keybinding by default in each VirtualFrame with keybinding assignment.

# Book

* REQ-BOK-0000X: A book shall use a stream to provide text content.
* REQ-BOK-0000X: A book shall have several pages to provide all content.
* REQ-BOK-0000X: A book shall provide a way to go to next page, previous page and quit.

# Image

* REQ-IMG-0000X: A image shall be display using ANSI codes. (Like Terminal Image Viewer do)



# Other

* REQ-GEN-0000X: (TBD) A DynamicFrame object shall manage movable, resizable window.
* REQ-GEN-0000X: (TBD) Thread helper to create parallel task for use in samples / help users.
