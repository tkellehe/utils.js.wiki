![#iter.js](http://tkellehe.github.io/utils.js/iter.js/images/iterjs_v1.png)

**iter.js** brings in a set of tools that creates iterators that iterator over the enumerable properties of objects.

Current version ```2.0.0```.

[iter.js](http://tkellehe.github.io/utils.js/iter.js/iter.js) 17.1KB

[iter.min.js](http://tkellehe.github.io/utils.js/iter.js/iter.min.js) 6.01KB

[iter.compressed.js](http://tkellehe.github.io/utils.js/iter.js/iter.compressed.js) 3.5KB

***
##iter([Object])
The main functionality comes from the ```iter``` function that is the only property attached to the scope. This function takes in an ```Object``` and returns back an *iterator* object.

```javascript
var o = { a: 0, b: 1, c: 2 },
    i = iter(o);
```

If nothing is changed within ```iter``` then ```i``` will be a ```basic_iterator```. In which all *iterators* inherit from.

***
###Members
The members of ```iter``` are the following:

| Members        | Returns       |
| ------------- |:-------------:|
| VERSION | String |
| nullptr | Object |
| is([Object])  | Boolean       |
| length([Object])| Number        |
| basic([Object]) | ```basic_iterator``` |
| lite([Object]) | ```lite_iterator``` |
| smart([Object]) | ```smart_iterator```|
| setTo.\<option\>() | ```iter``` |

