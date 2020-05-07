Fingon uses default sounds, musics and MIDI instruments to give a nice audio rendering to the widgets. Like another look and feel, it is possible to change these settings thanks to a few properties defined in the javax.swing.UIManager object. 

How to get the value of a global property: 

`URL buttonPressedSound = (URL)UIManager.get("Button.pressedSound");`

How to set the value of a global property: 

`UIManager.put("Button.pressedSound", getClass().getResource("mySound.wav"));`

If you set a null value, the resource won't be used. For example, if you want to not play a sound when the user clicks the buttons, set a null URL and no sound will be played. These values are global to all the instances of a given component. For example, once you have set a value with `UIManager.set("Button.pressedSound", ...)`, all the buttons in your application will play this sound when pressed. 

  
It is also possible to define these resources at the instance level. For each of these global settings, a client property exists on the component itself. 

How to get the value of a local property: 

`URL buttonPressedSound = (URL)myButton.getClientProperty("pressedSound");`

How to set the value of a local property: 

`myButton.putClientProperty("pressedSound", getClass().getResource("mySound.wav"));`

Thanks to this, each instance of button in your application can play a different sound when pressed. If the property is set to null, the look and feel will fallback to the global property. 


Here is the list of available properties for each component: 

Components | Global property | Local property | Description | Type
--- | --- | --- | --- | ---
JPasswordField | PasswordField.keyTypedSound | keyTypedSound | Sound played when a key is typed | java.net.URL
JButton, JMenuItem | Button.pressedSound | pressedSound | Sound played when a one-state button is actioned | java.net.URL
JToggleButton, JCheckbox, JRadioButton, JCheckboxMenuItem, JRadioMenuItem | Button.selectedSound | selectedSound | Sound played when a two-state button is ckecked | java.net.URL
JToggleButton, JCheckbox, JRadioButton, JCheckboxMenuItem, JRadioMenuItem | Button.unselectedSound | unselectedSound | Sound played when a two-state button is unckecked | java.net.URL
JProgressBar | ProgressBar.backgroundMusic | backgroundMusic | Music played while an indeterminate progress bar is running | java.net.URL
JProgressBar | ProgressBar.intermediateSound | intermediateSound | Sound played when a determinate progress bar increases its value | java.net.URL
JProgressBar | ProgressBar.finalSound | finalSound | Sound played when a determinate progress bar reaches its maximum value | java.net.URL
JOptionPane | OptionPane.informationSound | informationSound | Sound played when an information option pane pops up | java.net.URL
JOptionPane | OptionPane.questionSound  |questionSound | Sound played when a question option pane pops up |  java.net.URL
JOptionPane | OptionPane.warningSound | warningSound | Sound played when a warning option pane pops up |  java.net.URL
JOptionPane | OptionPane.errorSound | errorSound | Sound played when an error option pane pops up | java.net.URL
JSlider | Slider.instrument | instrument | The MIDI instrument used to play a note when the user slides the cursor | java.lang.Integer
JScrollbar | ScrollBar.instrument | instrument | The MIDI instrument used to play a note when the user drags the scrollbar | java.lang.Integer
JTree | Tree.expandedSound | expandedSound | Sound played when the user expands a node | java.net.URL
JTree | Tree.collapsedSound | collapsedSound | Sound played when the user collapses a node | java.net.URL
