### WebIDL

interface **ISyncProtocol** {<br/>
&emsp;**sync** (<br/>
&emsp;&emsp;[IPersistedContext](IPersistedContext) context,<br/>
&emsp;&emsp;[EnforceRange] optional unsigned long long version);
  readonly    attribute any                                        result;
  attribute EventHandler                               onerror;
};
