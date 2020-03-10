# Using
You need just include file **JString.php** to your project, then you can just create string object like this:

    $string = new JString("some text");
    echo $string;

You can use string objects like a regular string, because it uses PHP's magic method **__toString()**

# Method overview

## Static methods
<table>
<tr>
<th>Method</th>
<th>Return</th>
<th>Description</th>
</tr>
<tr>
<td>from($string)</td>
<td>JString</td>
<td>
Creates new JString object. Using this is method is good idea, if you want to create and do something with your string in single line. For example:

`$myString = JString::from("a_big_one")->toCamelCase();`

<b>$string</b> can be regular string or JString object</td>
</tr>
</table>

## Methods, affecting original string
<table>
<tr>
<th>Method</th>
<th>Return</th>
<th>Description</th>
</tr>
<tr>
<td>append($string)</td>
<td>JString</td>
<td>
Appends a string to object.

<b>$string</b> can be regular string or JString object</td>
</tr>
<tr>
<td>insert($index, $string)</td>
<td>JString</td>
<td>Inserts <b>$string</b> (JString or regular string) to original string at given <b>$index</b> (int) </td>
</tr>
</table>

## Methods, not affecting original string
<table>
<tr>
<th>Method</th>
<th>Return</th>
<th>Description</th>
</tr>
<tr>
<td>reverse()</td>
<td>JString</td>
<td>Returns reversed original string</td>
</tr>
<tr>
<td>getChars($start, $end)</td>
<td>Array</td>
<td>Returns array of a regular string, contains chars from original string

You may set intervals from <b>$start</b> (int) to <b>$end</b> (int), if you want
</td>
<td></td>
</tr>
<tr>
<td>charAt($position)</td>
<td>Regular string</td>
<td>Returns char at given <b>$position</b></td>
</tr>
<tr>
<td>equals($string)</td>
<td>boolean</td>
<td>Compares original string to given <b>$string</b> (JString or regular string)

<b>This method is nessesary, because standart PHP's compare operator == not working for objects</b>
</td>
</tr>
<tr>
<td>startsWith($string)</td>
<td>boolean</td>
<td>Returns true, if original string starts with <b>$string</b> (JString or regular string) </td>
</tr>
<tr>
<td>endsWith($string)</td>
<td>boolean</td>
<td>Returns true, if original string ends with <b>$string</b> (JString or regular string)</td>
</tr>
<tr>
<td>indexOf($string, $offset = 0)</td>
<td>int</td>
<td>Find the first occurence of <b>$string</b> (JString or regular string) and returns it index or -1 if it is not found. 

You may also set <b>$offset</b> (int) index</td>
</tr>
<tr>
<td>lastIndexOf($string, $offset = 0)</td>
<td>int</td>
<td>Find the last occurence of <b>$string</b> (JString or regular string) and returns it index or -1 if it is not found. 

You may also set <b>$offset</b> (int) index</td>
</tr>
<tr>
<td>substring($start = 0, $end = 0)</td>
<td>JString</td>
<td>Gives substring from original string</td>
</tr>
<tr>
<td>concat($string)</td>
<td>JString</td>
<td>Concatenates original string with given <b>$string</b> (JString or regular string) and returns new JString object</td>
</tr>
<tr>
<td>replace($what, $with)</td>
<td>JString</td>
<td>Replaces all occurences of <b>$what</b> (JString or regular string) with <b>$with</b> (JString or regular string) and returns new JString</td>
</tr>
<tr>
<td>trim()</td>
<td>JString</td>
<td>Removes whitespaces from left and right in original string and returns new JString object</td>
</tr>
<tr>
<td>toLowerCase()</td>
<td>JString</td>
<td>Changes all symbols from original string to lowercase and returns new JString object</td>
</tr>
<tr>
<td>toUpperCase()</td>
<td>JString</td>
<td>Changes all symbols from original string to uppercase and returns new JString object</td>
</tr>
<tr>
<td>contains($string)</td>
<td>boolean</td>
<td>Returns true, if original string contains <b>$string</b> (JString or regular string)</td>
</tr>
<tr>
<td>isEmpty()</td>
<td>boolean</td>
<td>Returns true, if original string is empty</td>
</tr>
<tr>
<td>replaceFirst($what = null, $with = null)</td>
<td>JString</td>
<td>Replaces first occurence of <b>$what</b> (JString or regular string) with <b>$with</b> (JString or regular string) </td>
</tr>
<tr>
<td>replaceLast($what = null, $with = null)</td>
<td>JString</td>
<td>Replaces last occurence of <b>$what</b> (JString or regular string) with <b>$with</b> (JString or regular string) </td>
</tr>
<tr>
<td>split($string)</td>
<td>Array</td>
<td>Creates array of JString objects, that is created from original string splitted by <b>$string</b> (JString or regular string)</td>
</tr>
<tr>
<td>htmlSpecialChars()</td>
<td>JString</td>
<td>Encodes original string with htmlspecialchars() function and returns new JString object</td>
</tr>
<tr>
<td>htmlSpecialCharsDecode()</td>
<td>JString</td>
<td>Decodes original string with htmlspecialchars_decode() function and returns new JString object</td>
</tr>
<tr>
<td>stripTags()</td>
<td>JString</td>
<td>Strips tags from original string and returns new JString object</td>
</tr>
<tr>
<td>stripSlashes()</td>
<td>JString</td>
<td>Returns new JString object, created from stripslashes() function called for original string</td>
</tr>
<tr>
<td>toCamelCase()</td>
<td>JString</td>
<td>Returns new JString object, converted to CamelCase, for example: `do_something` will be converted to `doSomething`</td>
</tr>
<tr>
<td>fromCamelCase()</td>
<td>JString</td>
<td>Returns new JString object, converted from CamelCase</td>
</tr>
<tr>
<td>trimTo($count)</td>
<td>JString</td>
<td>Returns new JString object, trimmed by first space by left of the $count position, with `...` added. For example:

`echo JString::from('Some string with spaces')->trimTo(14);`

will output:

`Some string ...`

</td>
</tr>
<tr>
<td>recursiveReplace($what, $to)</td>
<td>JString</td>
<td>
Returns new JString object, with recursive replaced string <b>$what</b> to string <b>$to</b>. For example you want, to remove all percent symbol duplicates from string like that: 

`Some%%%%string%with%%%%%a%%lot%%%%%of%%percent%%symbols`

, then you will call this method like that:

`$string->recursiveReplace("%%", "%")` 

and it will give you 

`Some%string%with%a%lot%of%percent%symbols`

</td>
</tr>
</table>

# Examples

## Example #1
    $jString = new JString("Some input STRING  ");
    if($jString->trim()->toLowerCase()->endsWith("ing")){
      echo "yes"; //
    }else{
      echo "no";
    }
Will output **yes**

## Example #2
    $jString = new JString("Some input string");
    echo $jString->replace("input", "output")->replace("Some", "The");
Will output **The output string**