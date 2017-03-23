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
    public Object transform(final Object value, 
                            final String... parameters) throws Exception {
        final String data = ToString.cast(value);
        if(Objects.isNull(data) ||
                data.isEmpty()){
            return null;
        }

        if(data.equalsIgnoreCase(YES_DATA)){
            return 1;
        } else if(data.equalsIgnoreCase(NO_DATA)){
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
4. Create custom field chain:
```java
public class CustomFieldDelimitedChain<T, U extends DelimetedModel> implements DelimitedChain<T, U> {
    private DelimitedChain<T, U> next = null;

    public CustomFieldDelimitedChain(final DelimitedChain<T, U> next) {
        this.next = next;
    }

    public CustomFieldDelimitedChain() {
        this.next = null;
    }

    @Override
    public void execute(final Annotation annotation, 
                        final Field field, 
                        final List<T> data, 
                        final U tuple) throws Exception {
        if (annotation instanceof DelimitedField) {
            final DelimitedField fieldAnnotation = (DelimitedField) annotation;
            Objects.requireNonNull(fieldAnnotation);

            final Class<? extends TypeTransform> clazzTransform = fieldAnnotation.transform();
            final TypeTransform transform = CustomTypeTransformFactory.get(clazzTransform);
            Objects.requireNonNull(transform);

            final Integer index = fieldAnnotation.index();

            final Object setData = transform.transform(data.get(index));
            {
                ReflectionUtil.setFieldValue(field, tuple, setData);
            }
        } else if (Objects.nonNull(next)) {
            next.execute(annotation, field, data, tuple);
        }
    }
}
```
5. Create custom strategy:
```java
public class CustomTextDelimitedStrategy<T, U extends DelimetedModel> implements DelimitedStrategy<T, U> {
    private final DelimitedChain<T, U> chain =
            new BigDecimalDelimitedChain<>(
              new BigIntegerDelimitedChain<>(
                new BooleanDelimitedChain<>(
                  new DateDelimitedChain<>(
                    new DoubleDelimitedChain<>(
                      new FloatDelimitedChain<>(
                        new IntegerDelimitedChain<>(
                          new LongDelimitedChain<>(
                            new StringDelimitedChain<>(
                              new CustomFieldDelimitedChain<>())))))))));

    @Override
    public U execute(final List<T> data, 
                     final Supplier<U> instance, 
                     final Class<? extends DelimetedModel> clazzModel) throws Exception {
        final U tuple = instance.get();
        {
            final List<Field> fields = Arrays.asList(clazzModel.getDeclaredFields());
            for (Field field : fields) {
                final List<Annotation> annotations = Arrays.asList(field.getAnnotations());
                final Annotation annotation = annotations.stream()
                        .filter(item -> Objects.nonNull(item.annotationType().getAnnotation(Delimited.class)))
                        .findFirst()
                        .orElse(null);

                if (Objects.nonNull(annotation)) {
                    chain.execute(annotation, field, data, tuple);
                }
            }
        }
        return tuple;
    }
}
```
6. Create mapper:
```java
final DelimitedObjectMapper<String, Model> mapper = new TextDelimitedBuilder<Model>()
                .clazz(Model.class)
                .instance(Model::new)
                .split((line, delimiter) -> Arrays.asList(line.split(Pattern.quote(delimiter), -1)))
                .strategy(new CustomTextDelimitedStrategy<>())
                .build();
```
7. Mapping:
```java
final String line = "Yes;No";
final List<String> data = Collections.singletonList(line);
final List<Model> result = mapper.map(data);
```


