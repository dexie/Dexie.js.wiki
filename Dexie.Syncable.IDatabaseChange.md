### Interface

interface **IDatabaseChange** {<br/>
&emsp;**Number** type;<br/>
&emsp;**String** table;<br/>
&emsp;**_any_** key;<br/>
};

interface **IDatabaseCreateChange** : **IDatabaseChange** {<br/>
&emsp;**Object** obj;<br/>
};

interface **IDatabaseUpdateChange** : **IDatabaseChange** {<br/>
&emsp;**Object** mods;<br/>
};

### Description

