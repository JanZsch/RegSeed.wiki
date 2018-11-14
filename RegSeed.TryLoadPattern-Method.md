
Method for loading a regex pattern that is used for random string generation.

## TryLoadPattern(string)

```csharp

public IParseResult TryLoadPattern(string regexPattern);

```

#### Returns

[IParseResult](https://github.com/JanZsch/RegSeed/wiki/IParseResult-API)

Return value contains information on the loading success of the pattern and, in case loading failed, the position and nature parsing error - the latter in form of an [error code](https://github.com/JanZsch/RegSeed/wiki/Error-Codes-an-their-meaning).  
The loading succeeded when `tryLoadPatternResult.IsSuccess == true`.
 
  ---
  
  [Previous](https://github.com/JanZsch/RegSeed/wiki/RegSeed.EnableStandardWildards-Method)  
  [Next](https://github.com/JanZsch/RegSeed/wiki/RegSeed/RegSeed.Generate-Method)