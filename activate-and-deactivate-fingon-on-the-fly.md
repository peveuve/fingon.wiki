You don't need to restart your application to remove the auxiliary look and feel from your application: 

```
LookAndFeel auxiliaryLaF = new FingonLookAndFeel();
..._
UIManager.removeAuxiliaryLookAndFeel(auxiliaryLaF);
SwingUtilities.updateComponentTreeUI(yourContainer);
```
  
If you want to reactivate the auxiliary look and feel, still on the fly: 

```
UIManager.addAuxiliaryLookAndFeel(auxiliaryLaF);
SwingUtilities.updateComponentTreeUI(yourContainer);
```
  
The whole UIs of your container (your window usually) will be refreshed, including the main look and feel UIs. 
