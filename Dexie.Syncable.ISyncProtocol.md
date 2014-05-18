### WebIDL

interface ISyncProtocol {
  sync (IPersistedContext context, [EnforceRange] optional unsigned long long version);
  readonly    attribute any                                        result;
  attribute EventHandler                               onerror;
};