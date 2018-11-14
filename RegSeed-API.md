
Provides Methods for loading and generating strings matching regex patterns.  

```csharp
public class RegSeed
```

## Constructor

|    |       |
|:------------------------------------------ | :-------------|
| [`RegSeed(Random, IParserAlphabet)`](https://github.com/JanZsch/RegSeed/wiki/RegSeed-Constructor#RegSeed()) |  This constructor allows you to pass a custom Random instance or a custom [parser alphabet]() defining all characters allowed in a regex pattern. This constructor requires loading the regex pattern via the *TryLoadRegexPattern* method.|
| [`RegSeed(string, Random, IParserAlphabet)`](https://github.com/JanZsch/RegSeed/wiki/RegSeed-Constructor#RegSeed(string,-Random,-IParserAlphabet)) |    Works similar to the latter constructor only that the regex pattern will be loaded instantly.   |
| [`RegSeed(IRandomGenerator, IParserAlphabet)`](https://github.com/JanZsch/RegSeed/wiki/RegSeed-Constructor#RegSeed(IRandomGenerator,-IParserAlphabet)) | Instead of relying on the standard Microsoft random generator, you can provide your own implementation for generating random integers. |  

## Properties

|    |       |
|:------------------------------------------ | :-------------|
| [`MaxCharClassInverseLength`](https://github.com/JanZsch/RegSeed/wiki/RegSeed.MaxCharClassInverseLength-Property) | Returns the maximum length of a character or character class complement expression | 

## Methoden

|    |    |
|:-- |:-- |
| [`SetMaxCharClassInverseLength(int)`](https://github.com/JanZsch/RegSeed/wiki/RegSeed.SetMaxCharClassInverseLength-Method) | Set the maximally possible length of a character's or character class' complement | 
| [`EnableStandardWildCards()`](https://github.com/JanZsch/RegSeed/wiki/RegSeed.EnableStandardWildCards-Method) | Allow standard wild cards such as '\w', '\d', ... | 
| [`TryLoadRegexPattern(string)`](https://github.com/JanZsch/RegSeed/wiki/RegSeed.TryLoadPattern-Method) | Load the regex pattern that is used for string generation | 
| [`Generate()`](https://github.com/JanZsch/RegSeed/wiki/RegSeed.Generate-Method) | Generates a random string based on a regex pattern | 


---

[Previous](https://github.com/JanZsch/RegSeed/wiki/API)  
[Next](https://github.com/JanZsch/RegSeed/wiki/RegSeed-Constructor)