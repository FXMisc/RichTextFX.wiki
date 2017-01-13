# General principles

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



# Core classes

The following diagram shows the core classes which RichTextFX uses internally (use "Open image in new tab" from your browser's context menu to get a larger image). They are described in more detail below.


![Class Diagram](https://github.com/afester/RichTextFX/blob/doc/images/RichTextFX.png)

Essentially, the code is divided into two packages: the Model part (org.fxmisc.richtext.model) and the View part (org.fxmisc.richtext). The Model contains the structure of the document, and the View uses the Model to render the document in a JavaFX scene.

### The core Model classes are:

* Paragraph

  This is one Paragraph of the document. Depending on whether the text is wrapped, it corresponds to a single line or it can also span multiple lines. A Paragraph contains of a list of SEG objects which make up the individual segments of the Paragraph. By providing a specific segment object and an associated segment operations object, all required data and the necessary operations on this data for a single segment can be provided. For example, `StyledText<S>` is a segment type which is used in the StyledTextArea, a text area which can render simple text only (which is already sufficient to implement all kinds of code editors). For more complex requirements (for example, when images shall be part of the document) a different segment type must be provided (which can make use of `StyledText<S>` for the text part and add another segment type for images). Note that Paragraph is an immutable class - to modify a Paragraph, a new Paragraph object must be created. Paragraph itself contains some methods which take care of this, such as concat() which appends some Paragraph to the current one and returns a new Paragraph.

* StyledDocument

  StyledDocument is an interface to the document itself. Its implementation class (ReadOnlyStyledDocument) contains essentially a list of Paragraph objects. [pending: EditableStyledDocument]

* TwoLevelNavigator / Position / TwoDimensional

  These classes and interfaces are used as a pointer into the document to specify a particular position inside the document. Essentially, a TwoLevelNavigator contains a major index (such as the Paragraph index within the document) and a minor index (such as the segment index within the Paragraph).

### The core View classes are:

* TextExt

   This is an extension of the JavaFX Text class which adds some missing rendering options, such as a background shape.

* ParagraphText

  This is the container for the Text objects. It is essentially a TextFlow so that it takes care of layouting the text segments.

* ParagraphBox

  This class adds a label (such as a line number) in front of the Paragraph text.

Note that the layouting makes use if the FlowLess component.

* GenericStyledArea

  This is a generic rich text area which can be parameterized to render any kind of rich text. This is also the class which needs to be sub classed when custom objects shall be rendered.

* StyledTextArea and its sub classes

  StyledTextArea is only capable of rendering StyledText segments. This class hierarchy can be used to implement text editors such as code editors with syntax highlighting.


# Implementing a custom object
