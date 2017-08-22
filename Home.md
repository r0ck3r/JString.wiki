Not ready yet

# Using
You need just include file **JString.php** to your project, then you can just create string object like this:

    $string = new JString("some text");
    echo $string;

You can use string objects like a regular string, because it uses PHP's magic method **__toString()**

# Method overview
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

**$string** can be regular string or JString object</td>
</tr>
<tr>
<td>insert($index, $string)</td>
<td>JString</td>
<td>Inserts **$string** to original string at given **$index**</td>
</tr>
<tr>

</tr>
</table>