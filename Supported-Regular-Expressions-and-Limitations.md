## Backus-Naur-Form

RegSeed supports regular expressions that can be expressed by the following Backus-Naur-Form:

```
<RE> 		::= <union>
<union> 	::= <union> "|" <concat> | <concat>
<concat> 	::= <concat><repeat> | <repeat>
<repeat>        ::= <compl> | <compl> {n,} | <compl> {n,m} | <compl> {n} | <compl> {,n} | <compl> + | <compl> * | <compl> ? 
<compl> 	::= ~ <compl> | <elementary>
<elementary> 	::= <charclass> | <negcharclass> | <group> | <any> | <char> 
<group> 	::= "(" <RE> ")"
<any>	 	::= "."
<char> 		::= any non metacharacter | "\" metacharacter
<charclass> 	::= "[" <charset> "]"
<negcharclass> 	::= "[^" <charset> "]"
<charset> 	::= <charset><charset> | <range> | <char>
<range> 	::= <char> "-" <char>
```

Thereby, the sub-expressions used in the above BNF have the following meaning:

| Sub-Expression | Meaning |
| -------------- | ------- |
| <union> | a collection of <concat>-expressions where one of the specified <concat>'s is chosen: |
|         | red \| green \| yellow  --> red **or** green **or** yellow   |  


### Limitations

As can be seen from the above Backus-Naur-Form, *RegSeed* does not accept all regular expressions that are otherwise supported by the .net standard. Some of the missing expressions can be remedied others can't (at least at the moment). 

1. There is no inherent support for wild cards. However, by calling the string extension *ReplaceRegexWildCards* provided by RegSeed on the regex pattern, the standard wild cards, such as *\d*, *\w*, *\W* and so on, are replaced by equivalent but supported regular expressions.  
	```cs
	public void Main(string[] argv)
	{
	    const string pattern = @"\w{5,10}";
	    var regseed = new RegSeed(pattern.ReplaceRegexWildCards());
	
	    Console.WriteLine(regseed.Generate());
	}
	```

	The following wild cards are replaced by the method  *ReplaceRegexWildCards*:  
 
	| Wild Card | Equivalent Regular Expression   |
	| :-------: | ------------------------------- |
	| \d        | [0-9]                           |
	| \D        | [^0-9]                          |
	| \w        | [a-zA-Z0-9_]                    |
	| \W        | [^a-zA-Z0-9_]                   |
	| \s        | [*space*\|*tabstop*\|*newline*] |
	| \S        | [^*space*\|*tabstop*\|*newline*]|
  

2. There is, so far, no support for look-ahead/behind operators. The reason is that it would be possible to create expressions that are always false and, hence, no valid random string exists.