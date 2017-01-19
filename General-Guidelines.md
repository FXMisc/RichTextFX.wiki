RichTextFX is a JavaFX rich text rendering and editing engine. However, it is not meant to be a complete rich text editor ("Batteries not included"), but it should be easily extensible so that any kind of rich text can be rendered and edited.

The design of RichTextFX is based on several core principles:

* Prefer delegation over inheritance

  Even though this might lead to duplicated code in some cases, delegation should be preferred over inheritance whenever it makes sense. This is a core Java principle and not completely specific to RichTextFX, but RichTextFX explicitly follows that principle.

* Prefer parameterized types over delegation

  Instead of delegating to a base class and let the user subclass the base class, use a type parameter. This is much more type safe since it does not require casts in many cases.

* Functional interfaces

  RichTextFX makes heavy use of functional interfaces and lambdas introduced in Java 8. This allows to parameterize the behavior of the engine, such as how to apply a style to a JavaFX node which is rendered on the screen. Together with the parameterized types, a very strongly typed API can be provided.

* Reactive programming

  RichTextFX makes heavy use of the ReactFX library to leverage reactive programming. This is very useful to execute any kind of code when some condition occurs, for example when values change or when events are published to an event stream.
Make sure to check https://github.com/TomasMikula/ReactFX/wiki when you start hacking on RichTextFX!
