
## Observables and Subscribers
### The Observable
  - the Observable is a push-based, composable iterator. For a given Observable<T>, it pushes items (called emissions) of type T through a series of operators until it finally arrives at a final Observer, which consumes the items. 
  - Three methods: onNext, onComplete, onError
  - Observable.create()
![observableCreate](https://user-images.githubusercontent.com/31788288/150820417-b4c49e40-672a-4bfe-8a2b-43cbc8188ae7.png)
![observableCreate1](https://user-images.githubusercontent.com/31788288/150820805-274fbdea-bb75-4210-a326-52aa2c399889.png)
  - Observable.just()
![observableJust](https://user-images.githubusercontent.com/31788288/150839949-161963b7-7697-4342-8a5f-54f82b4a1055.png)
  - Observable.fromIterable()
![observableIterable](https://user-images.githubusercontent.com/31788288/150840102-0e93e52c-aa8e-46bc-a64c-8a03ceb2a0be.png)