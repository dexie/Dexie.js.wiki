### WebIDL

interface ISyncProtocol {<br/>
&emsp;sync (&emsp;[IPersistedContext](IPersistedContext) context,<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;[EnforceRange] optional unsigned long long version);
  readonly    attribute any                                        result;
  attribute EventHandler                               onerror;
};
