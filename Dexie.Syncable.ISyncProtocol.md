### WebIDL

interface ISyncProtocol { <br/>
    sync ([IPersistedContext](IPersistedContext) context, [EnforceRange] optional unsigned long long version);
  readonly    attribute any                                        result;
  attribute EventHandler                               onerror;
};