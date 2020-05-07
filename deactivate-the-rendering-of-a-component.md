If you don't want to have audio rendering for a given component, let's say JCombobox, you can write the following line of code: 
```
LookAndFeel fingonlaf = new FingonLookAndFeel();
fingonlaf.getDefaults().remove("ComboBoxUI");
UIManager.addAuxiliaryLookAndFeel(fingonlaf);
```
The key given in parameter to the remove() method is the class name of a component UI found in the package javax.swing.plaf.
Each JComponent class in javax.swing has its own ComponentUI class associated in javax.swing.plaf.
For example, JButton is associated to ButtonUI. 
