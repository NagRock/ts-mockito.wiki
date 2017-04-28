# Breaking changes in 2.x version

## Recording multiple behaviors 

To be more compatible with Java Mockito version recording of multiple behaviors has been changed.


In **1.x** version to return multiple values one by one we had to do:
```
when(mockedFoo.getBar(anyNumber())).thenReturn('one');
when(mockedFoo.getBar(anyNumber()).thenReturn('two');
when(mockedFoo.getBar(anyNumber())).thenReturn('three');
```

In **2.x** version we can do it like in Java:
```
when(mockedFoo.getBar(anyNumber())).thenReturn('one').thenReturn('two').thenReturn('three');

// Or even easier:
when(mockedFoo.getBar(anyNumber())).thenReturn('one', 'two', 'three');
```

## Last stubbing is more important
Because in **1.x** version recording multiple has been separated to multiple `when` calls it was setting return values order. For example:
```
when(mockedFoo.getBar(anyNumber())).thenReturn('one');
when(mockedFoo.getBar(anyNumber()).thenReturn('two');
when(mockedFoo.getBar(anyNumber())).thenReturn('three');

const foo = instance(mockedFoo);

foo.getBar(1); // one
foo.getBar(1); // two
foo.getBar(1); // three
foo.getBar(1); // null - !!! no more defined values
```

In **2.x** version last stubbing is more important and will be repeated infinity:
```
when(mockedFoo.getBar(anyNumber())).thenReturn('one');
when(mockedFoo.getBar(anyNumber()).thenReturn('two');
when(mockedFoo.getBar(anyNumber())).thenReturn('three');

const foo = instance(mockedFoo);

foo.getBar(1); // three - last stubbing overrides previous ones!
foo.getBar(1); // three
foo.getBar(1); // three
```