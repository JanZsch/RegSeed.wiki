
Method to set the [MaxCharClassInverseLength](https://github.com/JanZsch/RegSeed/wiki/RegSeed.MaxCharClassInverseLength-Property) property.

### Remarks

The parameter specifies how long the complement of character or character class expression can maximally be, e.g.


| Expression | MaxCharClassInverseLength Value | Possible output |
| :--------- | :------------------------------: | :-------------- |
| ~a | 1 | b, c, d, ..., A, B, ..., 1, 2, ... |
| ~a | 3 | b, c, d, ..., aa, ab, ac, ..., aaa, aab, aac, ... |
| ~\[b-z\] | 1 | a, A, B, C, ..., 1, 2, 3, ... |
| ~\[b-z\] | 2 | a, A, B, C, ..., aa, ab, ac, ... |


## SetMaxCharClassInverseLength(int)

```csharp

public RegSeed SetMaxCharClassInverseLength(int maxCharClassInverseLength);

```

#### Parameter

**maxCharClassinverseLength** : int  

Defines the maximum length of a character or character class complement expression.

#### Returns

[RegSeed](https://github.com/JanZsch/RegSeed/wiki/RegSeed-API)

Returns the instance the method was called on to allow for a fluent configuration style;

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/de-de/dotnet/api/system.argumentnullexception?view=netcore-2.1)

Thrown when `maxCharClassinverseLength < 1`.

 
  ---
  
  [Previous](https://github.com/JanZsch/RegSeed/wiki/RegSeed.MaxCharClassInverseLength-Property)  
  [Next](https://github.com/JanZsch/RegSeed/wiki/RegSeed/RegSeed.EnableStandardWildCards-Method)