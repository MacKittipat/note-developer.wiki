* Promise vs RxJS
  * Promise work with single value such as single API call.
  * RxJS work with stream of data such as mouse click event.
* Observable is similar to wrapper of stream of data
  * https://rxjs.dev/api/index/class/Observable
  * http://reactivex.io/rxjs/class/es6/Observable.js~Observable.html
* Observer : 
  * https://rxjs.dev/api/index/interface/Observer
  * http://reactivex.io/rxjs/class/es6/MiscJSDoc.js~ObserverDoc.html
* Subscriber : 
  * https://rxjs-dev.firebaseapp.com/api/index/class/Subscriber
* Subscription :
  * https://rxjs-dev.firebaseapp.com/api/index/class/Subscription

Sample : 

```js
const { of, from, Observable } = require('rxjs');
const { map, filter } = require('rxjs/operators');

of('hello').subscribe(i => console.log(i));
from('hello').subscribe(i => console.log(i));
new Observable(observer => {
    observer.next(1);
    observer.next(2);
    observer.next(3);
    observer.complete();
}).subscribe(i => {
    console.log(i);
})
```

Reference : 
* https://rxjs.dev/guide/overview