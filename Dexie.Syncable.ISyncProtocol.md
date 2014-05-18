### WebIDL

interface ISyncProtocol { <br/>
&nbsp;&nbsp;&nbsp;&nbsp;sync ([IPersistedContext](IPersistedContext) context,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[EnforceRange] optional unsigned long long version);
  readonly    attribute any                                        result;
  attribute EventHandler                               onerror;
};