> This library implements the basic functionality for object transformation, but often it is required to extend the existing functional

## How to extend the existing functionality

For example:
* You have a string: 
`"Yes;No"`
* You need to convert a string to a model:
```java
public class Model {
    ...

    private Integer _1;
    private Integer _2;   

    ...
}
```
> Custom convert string to integer
1. Create custom transform class:
```java
public class CustomTransform implements TypeTransform {
    private static final String YES_DATA = "Yes";
    private static final String NO_DATA = "No";

    @Override
    public Object transform(Object value, String... parameters) throws Exception {
        final String data = ToString.cast(value);
        if(Objects.isNull(data) ||
                data.isEmpty()){
            return null;
        }

        if(data.equalsIgnoreCase(YES_DATA)){
            return 1;
        } else if(data.equalsIgnoreCase(YES_DATA)){
            return 0;
        } else {
            throw new Exception();
        }
    }
}
```
