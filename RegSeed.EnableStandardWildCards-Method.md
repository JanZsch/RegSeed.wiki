
Method to enable the usage of standard wild cards.

### Remarks

When this method was called on a *RegSeed* instance *before* the regex pattern was loaded, 
all standard wild cards will be replaced as listed below

 
	| Wild Card | Equivalent Regular Expression   |
	| :-------: | ------------------------------- |
	| \d        | [0-9]                           |
	| \D        | [^0-9]                          |
	| \w        | [a-zA-Z0-9_]                    |
	| \W        | [^a-zA-Z0-9_]                   |
	| \s        | [*space*\|*tabstop*\|*newline*] |
	| \S        | [^*space*\|*tabstop*\|*newline*]|


## EnableStandardWildCards()

```csharp

public RegSeed EnableStandardWildCards();

```

#### Returns

[RegSeed](https://github.com/JanZsch/RegSeed/wiki/RegSeed-API)

Returns the instance the method was called on to allow for a fluent configuration style;

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/de-de/dotnet/api/system.argumentnullexception?view=netcore-2.1)

Thrown when called on instance with regex pattern already loaded.

 
  ---
  
  [Previous](https://github.com/JanZsch/RegSeed/wiki/RegSeed.SetMaxCharClassInverseLength-Method)  
  [Next](https://github.com/JanZsch/RegSeed/wiki/RegSeed/RegSeed.TryLoadPattern-Method)