Things to write here:
* Gotchas and other quirks
* Bare minimum pattern to follow

### Gotchas and Other Quirks

#### If you want `undo/redo` to work properly...

The following three (3) conditions need to be met for undo/redo to work on custom segment objects (as noted by [Jugen in #403](https://github.com/TomasMikula/RichTextFX/issues/403#issuecomment-265667296)):

1. The `preserveStyle` parameter must be TRUE when invoking the `GenericStyledArea` constructor.
2. A properly implemented `Codec` for your `SEG` must be set via `GenericStyledArea.setStyleCodecs()`
3. The `Object.equals( Object obj )` method must be overridden and properly implemented by your `SEG`

#### If you want RichTextFX-specific CSS styling to work properly...
Your area's `nodeFactory` must return a `TextExt` object to display that text, not the regular `Text` object, in order for RichTextFX-specific CSS styling to work. 

### Bare Minimum Pattern to Follow

To implement a custom object, you will need to have three things:

1. A non-empty immutable version of your object
2. An empty immutable version of your object
3. A `SegOps` (an object that handles segment operations on your object).

#### Non-Text Custom Object Pattern (e.g. image, emoticon, shape, etc.)

Ideally, you would use an interface for your custom object, have both object versions implement this interface, and use only one object for the empty version of your object. For example...
````java
public interface CustomObject<S> {
    // relevant information

    // if you want to provide a Codec for your object, you should include it here
    static <S> Codec<CustomObject<S>> codec(Codec<S> styleCodec) {
        return new Codec<CustomObject<S>>() {

            @Override
            public String getName() {
                return "CustomObject<" + styleCodec.getName() + ">";
            }

            @Override
            public void encode(DataOutputStream os, CustomObject<S> i) throws IOException {
                // don't encode EmptyObject
                if (i.getStyle() != null) {
                    // encode object code here...
                    // encode style
                    styleCodec.encode(os, i.getStyle());
                }
            }

            @Override
            public CustomObject<S> decode(DataInputStream is) throws IOException {
                // decode object code here
                
                // decode style
                S style = styleCodec.decode(is);
                return new RealObject<>(/* object args */, style);
            }
        };
    }
}
public class RealObject<S> implements CustomObject<S> {
    // implementation
    // Note: setters should always return a new immutable RealObject
}
public class EmptyObject<S> implements CustomObject<S> {
    // style is null. No need to worry about NPEs being thrown
    // if you implement length-related methods correctly (see next point)
    private final S style = null;
    public final S getStyle() { return style; }

    // Note: setters should always return "this" or the single EmptyObject
}
````
Then, in your `CustomObjectOps` class, you would extend `SegmentOpsBase` for text-related objects or `NodeSegmentOpsBase` for non-text-related objects (e.g. shapes, images, etc.).

#### Custom Text-Based Segment Ops
````java
public class CustomTextObjectOps extends SegmentOpsBase<CustomObject<S>> {
    
    public CustomTextObjectOps() {
        super(new EmptyObject<>());
    }

    public int realLength(CustomObject<S> seg) {
        return seg.length();
    }

    public char realCharAt(CustomObject<S> seg, int index) {
        return seg.charAt(index);
    }

    public String realGetText(CustomObject<S> seg) {
        return seg.getText();
    }

    public CustomObject<S> subSequence(CustomObject<S> seg, int start, int end) {
        return seg.subSequence(start, end);
    }

    public CustomObject<S> subSequence(CustomObject<S> seg, int start) {
        return seg.subSequence(start);
    }

    public S realGetStyle(CustomObject<S> seg) {
        return seg.getStyle();
    }

    public CustomObject<S> realSetStyle(CustomObject<S> seg, S style) {
        return seg.setStyle(style);
    }

    @Override
    public Optional<CustomObject<S>> join(CustomObject<S> currentSeg, CustomObject<S> nextSeg) {
        // returns either an empty optional when the two cannot be merged
        //  or an optional containing the merged segment
        return Optional.empty();
    }

}
````

#### Custom Node-Based Segment Ops
````java
public class CustomNodeObjectOps<S> extends NodeSegmentOpsBase<CustomObject<S>, S> {

    public CustomNodeObjectOps() {
        super(new EmptyObject());
    }

    @Override
    public S realGetStyle(CustomObject<S> customObject) {
        return customObject.getStyle();
    }

    @Override
    public CustomObject<S> realSetStyle(CustomObject<S> customObject, S style) {
        return customObject.setStyle(style);
    }
}
````