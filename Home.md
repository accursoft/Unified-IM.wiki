### [Class Diagram](unified-im.svg)

[[unified-im.svg|Class Diagram]]

Events have been modelled as `<<event>>` attributes for clarity, and only the type argument of [`EventHandler<EventArgs<T>>`](../blob/master/Unified%20IM/EventArgs.cs) is shown.

* Begin by instantiating a concrete `Connection` implementation.

* Read the `Contacts` property after the `ContactListReceived` event fires.

* Build the Sandcastle documentation (or read the documentation comments) for further details.