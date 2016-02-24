* THIS METHOD IS PART OF NEXT RELEASE v1.3.0. CAN BE PREVIEWED IN BRANCH "es6" *

### Syntax

    table.where(indexOrPrimKey).startsWithAnyOfIgnoreCase(array) or
    table.where(indexOrPrimKey).startsWithAnyOfIgnoreCase(str1, str2, strN, ...)

### Parameters
<table>
<tr><td>indexOrPrimKey: String</td><td>Name of an index or primary key registered in <a href="Version.stores()">Version.stores()</a></td></tr>
<tr><td>array</td><td>Array of prefixes (strings) to look for</td></tr>
<tr><td>str1, str2, strN</td><td>Prefixes (strings) to look for</td></tr>
</table>

### Return Value

[Collection](Collection) or [WriteableCollection](WriteableCollection) depending on table type

