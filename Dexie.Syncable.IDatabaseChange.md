### Interface

interface **IDatabaseChange** {<br/>
&emsp;**Number** type;<br/>
&emsp;**String** table;<br/>
&emsp;**_any_** key;<br/>
};

interface **IDatabaseCreateChange** : **IDatabaseChange** {<br/>
&emsp;**Number** type = 1;<br/>
&emsp;**Object** obj;<br/>
};

interface **IDatabaseUpdateChange** : **IDatabaseChange** {<br/>
&emsp;**Number** type = 2;<br/>
&emsp;**Object** mods;<br/>
};

interface **IDatabaseDeleteChange** : **IDatabaseChange** {<br/>
&emsp;**Number** type = 3;<br/>
};

### Description

