Using the accessibility API of Swing, all components are described by a quick summary when gaining the focus, giving its name, icon description, type and status(es). If the user presses the F1 key, the speech synthesizer will give a description of the component, an accessible text given by the developer or the tooltip text otherwise. 

You can change this key and choose another one if you already use the F1 key in your application and don't want to change its behavior. To do so, simply specify a key stroke definition in this global property before any component instantiation: 

`UIManager.put("Fingon.helpKey", "&lt;modifiers&gt;* (&lt;typedID&gt; | &lt;pressedReleasedID&gt;)");`

see the KeyStroke javadoc for more details about the key stroke definition: <https://docs.oracle.com/javase/6/docs/api/javax/swing/KeyStroke.html#getKeyStroke(java.lang.String)>
