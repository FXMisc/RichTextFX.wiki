### Tabs not working

Don't use tabs. If you use a tab anywhere but the line start, on a line with multiple styles (multiple Text nodes in a TextFlow), it will most probably break the caret rendering. It is related to JavaFX issue [#RT-32398](https://javafx-jira.kenai.com/browse/RT-32398).

### Selected text color

Color of the selected text should be white. It is not. This is again related to JavaFX issue [#RT-32398](https://javafx-jira.kenai.com/browse/RT-32398).

### Following the current line

Automatic scrolling to always make the current line visible doesn't work reliably. Take a look if you can help with [this one](http://mail.openjdk.java.net/pipermail/openjfx-dev/2013-September/010449.html).