### WebIDL

interface **ISyncProtocol** {<br/>
&emsp;**sync** (<br/>
&emsp;&emsp;**[IPersistedContext](IPersistedContext)** context,<br/>
&emsp;&emsp;**DomString** url<br/>
&emsp;&emsp;<br/>
&emsp;&emsp;<br/>
&emsp;&emsp;[EnforceRange] optional unsigned long long version);
  readonly    attribute any                                        result;
  attribute EventHandler                               onerror;
};
