# RegSeed API

Provides Methods for loading and generating strings matching regex patterns.  

```csharp
public class RegSeed
```

## Constructor

|    |       |
|:------------------------------------------ | :-------------|
| [`RegSeed(Random, IParserAlphabet`]() |  This constructor allows you to pass a custom Random instance or a custom [parser alphabet]() defining all characters allowed in a regex pattern. This constructor requires loading the regex pattern via the *TryLoadRegexPattern* method.|
| [`RegSeed(string, Random, IParserAlphabet)`]() |    Works similar to the latter constructor only that the regex pattern will be loaded instantly.   |
| [`RegSeed(IRandomGenerator, IParserAlphabet)`]() | Instead of relying on the standard Microsoft random generator, you can provide your own implementation for generating random integers. |  

## Properties

|    |       |
|:------------------------------------------ | :-------------|
| [`MaxCharClassInverseLength`]() | Returns the maximum length of a character or character class complement expression | 

## Methoden

|    |    |
|:-- |:-- |
| [`SetMaxCharClassInverseLength(int)`]() | Returns the maximum length of a character or character class complement expression | 
| [`EnableStandardWildCards()`]() | Returns the maximum length of a character or character class complement expression | 
| [`TryLoadRegexPattern(string)`]() | Returns the maximum length of a character or character class complement expression | 
| [`Generate()`]() | Returns the maximum length of a character or character class complement expression | 
