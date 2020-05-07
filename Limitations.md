Due to their internal implementation, the following components of these look and feel don't work with Fingon: 

  * Substance look and feel: combobox, slider, menu item, button, toggle button and list. 
  * Quaqua look and feel: combobox. 

You can remove the support of components in Fingon in order to be able to use one of these look and feel. For example, you can remove the support of the combobox to be able to use the Quaqua look and feel, like this: 

```
LookAndFeel fingonlaf = new FingonLookAndFeel();
fingonlaf.getDefaults().remove("ComboBoxUI");
UIManager.addAuxiliaryLookAndFeel(fingonlaf);
```

  
The key given in parameter to the remove() method is the class name of a component UI found in the package javax.swing.plaf. Each JComponent class in javax.swing has its own ComponentUI class associated in javax.swing.plaf. For example, JButton is associated to ButtonUI. 
