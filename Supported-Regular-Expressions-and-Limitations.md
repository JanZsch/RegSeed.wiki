## Backus-Naur-Form

RegSeed supports regular expressions that can be expressed by the following Backus-Naur-Form:

```
<RE> 		::= <union>
<union> 	::= <union> "|" <intersection> | <intersection>
<intersection> 	::= <intersect> "&" <complement> | <complement>
<complement> 	::= ~ <complement> | <concat>
<concat> 	::= <concat><repeat> | <repeat>
<repeat>        ::= <elementary> | <elementary> {n,} | <elementary> {n,m} | <elementary> {n} | <elementary> {,n} | <elementary> + | <elementary> * | <elementary> ? 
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
| \<union\> | a collection of \<intersection\>-expressions where one of the specified \<concat\>'s is chosen | *'red \| green \| yellow'*  --> red **or** green **or** yellow | 
| \<intersection\> | A collection of \<complement\>-Expression where each subexpression must be fulfilled and one of the resulting possibilities is chosen. | *'[RrBb]ed \& [Rr]ed'*  --> red **or** Red | 
| \<complement\> | Generates any string that is *not* described by the complement expression | *'[RrBb]ed & ~([Bb]ed)'*  --> Red **or** red | 
| \<concat\> |  a concatenation of \<repeat\>-expressions | *'r(e\|E)d'* --> red **or** rEd |
| \<repeat\>| concatenates a \<compl\>-expression with its self accordingly to the specified integer range: |  |
|           |  *{n,m}* --> concatenates the \<compl\>-expression at least *n* but at most *m* times | *'a{1,3}'* --> a **or** aa **or** aaa   |
|           |  *{,m}* --> *\{0,m}\* | *'a{,2}'* --> '' **or** a **or** aa   |   
|           |  *{n,}* --> concatenates the \<compl\>-expression at least *n* times | *'a{2,}'* --> aa **or** aaa **or** ...   |
|           |  \* --> *\{0,\}* | *'a\*'* --> '' **or** a **or** aa **or** ...   |
|           |  + --> *\{1,\}* | *'a+'* --> a **or** aa **or** aaa **or** ...   |
|           |  ? --> *\{0,1\}* | *'a?'* --> '' **or** a |

### Limitations

As can be seen from the above Backus-Naur-Form, *RegSeed* does not accept all regular expressions that are otherwise supported by the .net standard. Some of the missing expressions can be remedied others can't (at least at the moment). 

1. There is no inherent support for wild cards. However, by calling the method *EnableStandardWildCards* on a *RegSeed* object prior loading the regex pattern, the standard wild cards, such as *\d*, *\w*, *\W* and so on, are replaced by equivalent but supported regular expressions.  

	```cs
	public void Main(string[] argv)
	{
	    const string pattern = @"\w{5,10}";
	    var regseed = new RegSeed().EnableStandardWildCards();
            regseed.TryLoadPattern(pattern);
	
	    Console.WriteLine(regseed.Generate());
	}
	```

	The following wild cards are replaced when the method *EnableStandardWildCards* was called:  
 
	| Wild Card | Equivalent Regular Expression   |
	| :-------: | ------------------------------- |
	| \d        | [0-9]                           |
	| \D        | [^0-9]                          |
	| \w        | [a-zA-Z0-9_]                    |
	| \W        | [^a-zA-Z0-9_]                   |
	| \s        | [*space*\|*tabstop*\|*newline*] |
	| \S        | [^*space*\|*tabstop*\|*newline*]|
  

2. There is, so far, no support for look-around operators. The reason is that it would easily be possible to create expressions that are always false and, hence, no valid random string exists.

---

[Previous](https://github.com/JanZsch/RegSeed/wiki/Getting-Started)  
[Next](https://github.com/JanZsch/RegSeed/wiki/Custom-Alphabets-and-RandomGenerators)

