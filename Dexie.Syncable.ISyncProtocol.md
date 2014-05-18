### WebIDL

interface ISyncProtocol {<br/>
&emsp;sync ([IPersistedContext](IPersistedContext) context,<br/>
&emsp;&emsp;[EnforceRange] optional unsigned long long version);
  readonly    attribute any                                        result;
  attribute EventHandler                               onerror;
};
