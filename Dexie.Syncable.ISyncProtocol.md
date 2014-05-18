### WebIDL

<pre>
interface ISyncProtocol {
    sync (</pre>[IPersistedContext](IPersistedContext)<pre> context,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[EnforceRange] optional unsigned long long version);
  readonly    attribute any                                        result;
  attribute EventHandler                               onerror;
};
</pre>