interface **ISyncProtocol** {<br/>
&emsp;**sync** (<br/>
&emsp;&emsp;**[IPersistedContext](Dexie.Syncable.IPersistedContext)** context,<br/>
&emsp;&emsp;**DomString** url,<br/>
&emsp;&emsp;**Object** options,<br/>
&emsp;&emsp;**Array&lt;[IDatabaseChange](Dexie.Syncable.IDatabaseChange)&gt;** changes,<br/>
&emsp;&emsp;****,<br/>
&emsp;&emsp;****,<br/>
&emsp;&emsp;****,<br/>
&emsp;&emsp;****,<br/>
&emsp;&emsp;****,<br/>
&emsp;&emsp;[EnforceRange] optional unsigned long long version);
  readonly    attribute any                                        result;
  attribute EventHandler                               onerror;
};
