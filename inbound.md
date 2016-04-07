A primary key is considered inbound if it's included in the objects.

#### Examples of inbound table

```js
db.version(1).stores({
    friends: "id"
});
```

```js
db.version(1).stores({
    friends: "id,name"
});
```

```js
db.version(1).stores({
    friends: "++id,name"
});
```


#### Example of non-inbound table

```js
db.version(1).stores({
    friends: ""
});
```

```js
db.version(1).stores({
    friends: ",name"
});
```

```js
db.version(1).stores({
    friends: "++,name"
});
```
