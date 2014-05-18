### Interface

interface **IDatabaseChange** {<br/>
&emsp;**Number** type; // 1 = CREATE, 2 = UPDATE, 3 = DELETE <br/>
&emsp;**String** table;<br/>
&emsp;**_any_** key;<br/>
};

interface **IDatabaseCreateChange** : **IDatabaseChange** {<br/>
&emsp;**Object** obj;<br/> // Created Object
};

interface **IDatabaseUpdateChange** : **IDatabaseChange** {<br/>
&emsp;**Object** mods;<br/> // Set of property paths and values
};

interface **IDatabaseDeleteChange** : **IDatabaseChange** {<br/>
};

### Description

