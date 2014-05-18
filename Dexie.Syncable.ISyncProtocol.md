interface **ISyncProtocol** {<br/>
&emsp;**sync** (<br/>
&emsp;&emsp;**[IPersistedContext](Dexie.Syncable.IPersistedContext)** context,<br/>
&emsp;&emsp;**String** url,<br/>
&emsp;&emsp;**Object** options,<br/>
&emsp;&emsp;**Array&lt;[IDatabaseChange](Dexie.Syncable.IDatabaseChange)&gt;** changes,<br/>
&emsp;&emsp;**any** baseRevision,<br/>
&emsp;&emsp;**Boolean** partial,<br/>
&emsp;&emsp;**any** syncedRevision,<br/>
&emsp;&emsp;**Function** applyRemoteChanges,<br/>
&emsp;&emsp;**Function** onChangesAccepted,<br/>
&emsp;&emsp;**Function** onSuccess,<br/>
&emsp;&emsp;**Function** onError,<br/>
&emsp;);<br/>
};
