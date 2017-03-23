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
2. Create custom transform factory:
```java
public class CustomTypeTransformFactory {
    private static final Map<Class<?>, TypeTransform> container = new HashMap<>();

    static {
        container.put(CustomTransform.class, new CustomTransform());
    }

    public static TypeTransform get(final Class<?> key) {
        final TypeTransform transform = container.get(key);
        if(Objects.isNull(transform)){
            return TypeTransformFactory.get(key);
        }
        return transform;
    }
}
```
3. Transform the model:
```java
@DelimitedRecord
public class Model implements DelimetedModel {
    ...

    @DelimitedField(index = 0, transform = CustomTransform.class)
    private Integer _1;

    @DelimitedField(index = 1, transform = CustomTransform.class)
    private Integer _2;

    ...
}
```







