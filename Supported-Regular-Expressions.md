### Limitations

<RE> 	::= 	<union>
<union> 	::= <union> "|" <concat> | <concat>
<concat> 	::= <concat><repeat> | <repeat>
<repeat>        ::= <compl> | <compl> {n,} | <compl> {n,m} | <compl> {n} | <compl> {,n} | <compl> + | <compl> * | <compl> ? 
<compl> 	::=	~ <compl> | <elementary>
<elementary> 	::=	<charclass> | <negcharclass> | <group> | <any> | <char> 
<group> 	::= 	"(" <RE> ")"
<any> 	::= 	"."
<char> 	::= 	any non metacharacter | "\" metacharacter
<charclass> 	::= 	"[" <charset> "]"
<negative-set> 	::= 	"[^" <charset> "]"
<charset> 	::= 	<charset><charset> | <range> | <char>
<range> 	::= 	<char> "-" <char>

1. no wild cards are supported directly (use helper/extension to prepare string before loading)
2. no support for look-ahead/behind operators -> explanation