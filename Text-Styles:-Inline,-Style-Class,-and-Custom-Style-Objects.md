### CSS Styles

When we say `style`, we mean CSS style. For example, the [JavaFX CSS Reference Guide for a Text object](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/doc-files/cssref.html#text) shows that it can be styled in a variety of ways:
````css
.text {
    /* Some CSS from Text itself */
    -fx-font: <font>;
    -fx-text-alignment: <alignment>;

    /* CSS inherited from Shape */
    -fx-fill: <paint>;
    -fx-stroke: <paint>;

    /* CSS inherited from Node */
    -fx-cursor: <cursor>;
    -fx-rotate: <number>;
}
````
Thus, there are two ways to style a `Text` object. 

1. via inline CSS styling: `text.setStyle("-fx-text-alignment: right;");`
    - This is useful for applying a specific style to only one instance.
2. via CSS style classes: `text.getStyleClass().add(".right-aligned-text");` where a style sheet with `.right-aligned-text { -fx-text-alignment: right; }` is added to the scene graph.
    - This is useful for applying a specific style to all instances of a class or styling things by category.

### Applying Styles

In `GenericStyledArea` (the base area which other areas subclass), one must denote what object should be used for the text's style and supply an `applyStyle` BiConsumer. In other words, when given a text object and its style object, how should it be styled? There are a number of ways to style it:

1. If you don't have a custom style object and merely want to style each Text object separately, you should just use `InlineCssTextArea`. Its style object is `String` and its `applyStyle` is `(Text text, String cssStyleString) -> text.setStyle(cssStyleString);`
2. If you don't have a custom style object and have text that should be styled according to certain categories (think code editors highlighting keywords in the language), you should use `StyleClassedTextArea` or `CodeArea` (a subclass of StyleClassedTextArea). Its style object is `Collection<String>` and its `applyStyle` is `(Text text, Collection<String> styleClasses) -> text.getStyleClass().addAll(styleClasses)`
3. If you want to use your own custom style object, you can use a `BiConsumer` from the first approach, the second approach, or supply one that mixes the two. The following example shows the mixture approach.
    ````java
    public class CustomStyleObject {
        private final boolean useRedText;
        private final int rotation;
        private final String backgroundStyleClass

        // getters & constructors removed for brevity
    }
    
    // then use this BiConsumer as your applyStyle:
    (Text text, CustomStylObject style) -> {
        // apply a style class first
        text.getStyleClass().add(style.getBackgroundStyleClass());

        // selectively apply css that overrides style class
        String cssStyle = "";
        if (style.isUseRedText() {
            cssStyle = "-fx-font-color: red;"
        }
        cssStyle = cssStyle + "-fx-rotation: " + rotation + ";";
        text.setStyle(cssStyle);
    }

    // then you would write in your project
    CustomStyleObject style = new CustomStyleObject(true, 40, ".red-text");
    int from = 10;
    int to = 30;
    area.setStyle(from, to, style);
    ````

### Style Class Pattern

This section merely shows the code pattern one must use to style text via style classes:

````java
// in your code
StyleClassedTextArea area = // creation code;
List<String> styleClasses = Arrays.asList(".red-text", ".text-with-caret");
int from = 10;
int to = 30;
area.setStyle(from, to, styleClasses);

// in your Application
Scene scene = // creation code
scene.getStyleSheets().add(YourCustomAreaObject.class.getResource("custom-styles.css").toExternalForm());
````

In a separate file called "custom-styles.css":
````css
.red-text {
    -fx-font-color: red;
}
.text-with-caret {
    -fx-font-cursor: hand;
}
````