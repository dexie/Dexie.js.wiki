Structure of database change object.

#### Properties
<table>
<tr><td width=120>rev : Number</td><td>The revision of this change</td></tr>
<tr><td>type: Number</td><td>Type of change. 1=CREATED, 2=UPDATED, 3=DELETED</td></tr>
<tr><td>key : any</td><td>Primary key of changed object</td></tr>
<tr><td>table : String</td><td>Table name of where the change took place</td></tr>
<tr><td>obj: Object</td><td>Only if type=1 (CREATED). Contains the created object.</td></tr>
<tr><td>mods: Object</td><td>Only if type=2 (UPDATED). Contains a set of keyPaths and values that has been modified in the object.</td></tr>
<tr><td>oldObj: Object</td><td>Only if type=2 (UPDATED) or 3 (DELETED). Contains the object as it was before the change.</td></tr>
<tr><td>source : any</td><td>Optional. Source of the modification. If the ´source´ property of the <a href="Transaction">Transaction</a> object was set to a value while performing a database operation, this value will be put in the change object. Can be used to ignore certain changes that origin from self.</td></tr>
</table>
