str_replace(what, new, where)
parameter 1: string to be replaced
parameter 2: new string
parameter 3: where the string is
it is case sensitive.

example:
$a="aGSFC";
`$b=str_replace("a","G",$a);`



str_repeat("string",times);

example:
`$str=str_repeat("a",25);`
`//will repeat a 25 times`


trim("string","char_list");

example:
`$a=trim("oaiechellooo","a e i o u");`
output:
hell

strtolower(value);
strtoupper(value);
strlen(value);
strrev(value); //reverse the string
strpos(value,"search string"); //string postion of the search string with in the string with index number if found, if not found it returns bool 0-false
example:
strpos($a,"c");

gettype(value); //gives datatype in string 
substr(string/value,int start,int length of string to be printed)
example:
echo substr("Hello world",6); //world
echo substr("Hello world",0,5) //Hello


Arrays: 
$var=(1,"gsfc",1.5);
`$b=$a[1];`
$a[2]=10.5;

Types:
1. Indexed arrays
2. Associative Arrays: "Key"==>"value"
	`$var = array("enrol"==>1, "sname"==>"Chandra","CGPA"==>1.5);`
	`$echo $var['enrol'];`
3. Multi-dimensional:
	2 demensional

For each loop
syntax:
	`foreach($arrayname as $var){}`
	`foreach($arrname as $key==>Value){}`
example:
	`$b=array("a"=>1,"b"=>"a","c"=>1.5);` 
	`foreach($b as $x=>$y)`
	`{` 
	`echo "$x=>$y <br>";`
	`}`


user defined function
`function bobo()`
`{`
`statement`
`}`
`$var=bobo();`
