### For using:
#### _Add the library path in pom.xml:_

    <repositories>
        <repository>
            <id>jcenter</id>
            <url>https://jcenter.bintray.com</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>github.ilevshevich.objectmapper</groupId>
            <artifactId>objectmapper-delimited</artifactId>
            <version>1.0.1</version>
        </dependency>
    </dependencies>

#### _Create model and mark fields by annotations @DelimitedRecord:_
> _You can specify a concrete delimiter for annotation, delimiter by default ";"_

For example: 
```java
@DelimitedRecord(delimiter = "|")
public class DelimitedModelTest implements DelimetedModel {
    ...

    @BigDecimalDelimitedField(index = 0)
    private BigDecimal _0;

    ...
}
```
> 1. _Model must implements interface DelimetedModel_
> 1. _Model must be mark annotation @DelimitedRecord_
> 1. _Model contains fields have a mark annotation @DelimitedField or more concrete from packet "extra"_
> 1. _In the mark annotation must been transfer the index of the line after parsing_
> 1. _In the annotation @DelimitedField must been transfer the transform for data processing_

#### _Create object mapper:_

For example:
```java
...

final DelimitedObjectMapper<String, DelimitedModelTest> mapper =
        new TextDelimitedBuilder<DelimitedModelTest>()
                .clazz(DelimitedModelTest.class)
                .instance(DelimitedModelTest::new)
                .split((line, delimiter) -> Arrays.asList(line.split(Pattern.quote(delimiter), -1)))
                .strategy(new TextDelimitedStrategy<>())
                .build();

...
```
> 1. _Method "clazz" takes "Class<? extends DelimetedModel>" of model_
> 1. _Method "instance" takes "Supplier\<T extends DelimetedModel\>" - how a concrete instance is been created_
> 1. _Method "split" takes "BiFunction<String, String, List\<String\>>" - how to process the current data line_
> 1. _Method "strategy" takes handler object of concrete processing data strategy_

#### _Call a method "map" for object mapping:_

For example:
```java
...

 final List<DelimitedModelTest> testResult = mapper.map(testData);

...
```

### [Simple test](https://github.com/iLevshevich/ObjectMapperDelimited/tree/master/src/test/java)