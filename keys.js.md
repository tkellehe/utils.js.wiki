![#keys.js](http://tkellehe.github.io/utils.js/keys.js/images/keysjs_v1.png)

**keys.js** brings in a set of tools that make it easier to handle keyboard events.

Current version ```1.0.0```.

[keys.js](http://tkellehe.github.io/utils.js/keys.js/dev/keys.js) 24.4KB

***
##keys()
```keys([KEY | CODE | SHORTCUT] [, ELEMENT])```

The basic functionality of the ```keys``` function is to create ```Key``` objects that listen to events on particular keys.

***
###Members
The members of ```keys``` are the following:

| Members        | Returns       |
| ------------- |:-------------:|
| __version__| String |
| isdown() | Boolean |
| ispressed() | Boolean |
| isup() | Boolean |
| plugin([String], [Function])  | Keys |
| tocode([KEY or SHORT]) | CODE |
| tokey(CODE or SHORT) | KEY |
| toshort(CODE or KEY) | SHORT |
| cancode([KEY or SHORT]) | Boolean |
| cankey(CODE or SHORT) | Boolean |
| canshort(CODE or KEY) | Boolean |
| iscode(CODE) | Boolean |
| iskey(KEY) | Boolean |
| isshort(SHORT) | Boolean |