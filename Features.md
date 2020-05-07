Each component has its own auditory rendering: 

  * button: says the label or emits a sound once the button is actioned. 
  * toggle button / radio button / checkbox: emits a different sound when the button is selected or unselected. 
  * menu item: says the label of the menu item when the mouse hovers it. Plays a sound if actioned. 
  * combobox: emits a sound when the button popping up the list is actioned, says the item hovered in the list, says the item selected or text typed if the combobox is editable. 
  * list: says the label of the selected item. 
  * tree: says the label of the selected node. Emits a different sound when a node is expanded or collapsed. Says a node was added or removed from a parent node. 
  * progress bar: plays a music when a progress bar is running in indeterminate state. Otherwise plays a sound each time the bar progresses, and a particular sound when the progression ends. If a string is displayed or updated in the progress bar, says it. 
  * textfield, textarea, editor pane, text pane: says the word just typed or the part of text selected. 
  * password field: emits a sound each time the user types a character. 
  * tooltip: says the text of the displayed tooltips. 
  * message dialog: says the message of the dialog and emits a sound according to the message type (error, warning, information). 
  * slider: if the ticks are displayed, emits a sound whose pitch and volume are linked to the value selected. The small values emit low pitch sounds, the big values emit high pitch sounds. Major ticks use maximum volume, minor ticks use medium ticks. If the labels are displayed, says the selected label instead. 
  * table: says the label of the selected cell, or the first cell of the selected row. Warns the user that a column has been moved, added or removed from the table. 
  * spinner: says the typed or selected value in the spinner. 
  * scroll bar: emits a series of sounds when the bar is dragged. Their pitch is proportional to the position in the progress bar: sounds emited to the left/top of the progress bar are low, the ones emited to the right/bottom of the progress bar are high. 
  * internal frame: says the title of the internal frame when activated, plays a sound when iconified, deiconified, opened and closed. 

  
Using the accessibility API of Swing, all components are described by a quick summary when gaining the focus, giving its name, icon description, type and status(es). If the user presses the F1 key, the speech synthesizer will give a description of the component, an accessible text given by the developer or the tooltip text otherwise. 

  
Additionally an icon appears in the system tray, displaying the language and the gender of the speech synthesizer. Double-click this icon displays a small window allowing to select another language and voice, change the volume, rate, pitch and pitch rate of the speech synthesizer. 
