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

| Sub-Expression | Meaning | Example |
| -------------- | ------- | ------- |
| \<union\> | a collection of \<concat\>-expressions where one of the specified \<concat\>'s is chosen | *'red \| green \| yellow'*  --> red **or** green **or** yellow | 
| \<concat\> |  a concatenation of \<repeat\>-expressions | *'r(e\|E)d'* --> red **or** rEd |
| \<repeat\>| concatenates a \<compl\>-expression with its self accordingly to the specified integer range: |  |
|           |  *{n,m}* --> concatenates the \<compl\>-expression at least *n* but at most *m* times | *'a{1,3}'* --> a **or** aa **or** aaa   |
|           |  *{,m}* --> *\{0,m}\* | *'a{,2}'* --> '' **or** a **or** aa   |   
|           |  *{n,}* --> concatenates the \<compl\>-expression at least *n* times | *'a{2,}'* --> aa **or** aaa **or** ...   |
|           |  \* --> *\{0,\}* | *'a\*'* --> '' **or** a **or** aa **or** ...   |
|           |  + --> *\{1,\}* | *'a+'* --> a **or** aa **or** aaa **or** ...   |
|           |  ? --> *\{0,1\}* | *'a?'* --> '' **or** a |
| \<compl\> | for each character class, the to be inverted expression is comprised of, the complement character class is taken | *'~(red)'* --> [^r][^e][^d] |

**Warning:**  
The \<union\>-Expression, i.e. '\|', does **not** behave like a *logical* OR operation under the complement operation. The reason is that '|' does not act characterwise but on *complete* expression.  

Consider, for instance, the following regular expression *'~(red | top)'*. For this regex RegSeed might create as a result the string 'top', as RegSeed first chooses one of the two choices and, afterwards, takes its complement. So, when in the first step the word 'red' was selected and then inverted, the word 'top' might actually be generated, as it lies in the complement of 'red', i.e. *[^r][^e][^d]*. By the same logic, the regex might also produce the word 'red' when the complement of 'top' is taken.  
This might however not be the result which was originally intended by the above regex pattern, namely that the generated string can anything *but* 'red' or 'top'.    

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
  

2. There is, so far, no support for look-around operators. The reason is that it would easily be possible to create expressions that are always false and, hence, no valid random string exists.