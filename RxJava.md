# BOOK:
  - Thomas Nield
  - Learning RxJava
## Observables and Subscribers
### The Observable
  - the Observable is a push-based, composable iterator. For a given Observable<T>, it pushes items (called emissions) of type T through a series of operators until it finally arrives at a final Observer, which consumes the items. 
  - Three methods: onNext, onComplete, onError
#### Observable.create()
![observableCreate](https://user-images.githubusercontent.com/31788288/150820417-b4c49e40-672a-4bfe-8a2b-43cbc8188ae7.png)
![observableCreate1](https://user-images.githubusercontent.com/31788288/150820805-274fbdea-bb75-4210-a326-52aa2c399889.png)
#### Observable.just()
![observableJust](https://user-images.githubusercontent.com/31788288/150839949-161963b7-7697-4342-8a5f-54f82b4a1055.png)
#### Observable.fromIterable()
![observableIterable](https://user-images.githubusercontent.com/31788288/150840102-0e93e52c-aa8e-46bc-a64c-8a03ceb2a0be.png)
#### Observable.range()
![observableRange](https://user-images.githubusercontent.com/31788288/150849772-884c331d-0ffa-4cd6-be97-7ef503aa4039.png)
#### Observable.rangeLong()
#### Observable.interval() : time based observable
    - because it operates on a timer, it needs to run on a separate thread and will run on the computation <b>Scheduler</b> by default
![observableInterval](https://user-images.githubusercontent.com/31788288/150850438-f8203634-e167-459c-a909-70a2d8bd752b.png)
    - this is a cold observable and if needed you can convert it using ConnectableObservable
![observableInterval1](https://user-images.githubusercontent.com/31788288/150851585-6114f2cb-5cfe-45d4-8ee1-8b2c3bfba50b.png)
#### Observable.future()
![observableFuture](https://user-images.githubusercontent.com/31788288/150851829-b5b3c4d1-64cc-443e-ba14-ce6303686a36.png)
#### Observable.empty() : this emit nothing but call onComplete()
![observableEmpty](https://user-images.githubusercontent.com/31788288/150852126-3a938eb6-7693-4916-8b2c-892eea6a0380.png)
#### Observable.never()
    - never calls onComplete(), forever leaving observers waiting for emissions but never actually giving any
    - This Observable is primarily used for testing and not that often in production
![observableNever](https://user-images.githubusercontent.com/31788288/150853998-476a50ce-56e1-4ae2-a56d-bbc12b59206a.png)
#### Observable.error() : 
    - calls onError()
    - mostly used for testing
![observableError](https://user-images.githubusercontent.com/31788288/150854515-a35935a5-d339-451f-8dbd-fde70384c74b.png)
#### Observable.defer()
    - it creates separate state for each observer
    - When using certain Observable factories, you may run into some nuances if your source is stateful and you want to create a separate state for each Observer
    - Your source Observable may not capture something that has changed about its parameters and send emissions that are obsolete
![observableDefer](https://user-images.githubusercontent.com/31788288/150930558-4d1e7eb2-d876-4a70-a374-6d4e5cdc5ed3.png)
![observableDefer1](https://user-images.githubusercontent.com/31788288/150930826-3698503c-12d2-459f-8f14-96193a747959.png)
#### Observable.fromCallable()
    - use it when we want to perform calculation or action while emitting the data
    - if that procedure throws an error, we want it to be emitted up the Observable chain through onError() rather than throw the error at that location in traditional Java fashion
    - Problem:
![observableCallable](https://user-images.githubusercontent.com/31788288/150933703-b96e142f-a79c-4417-8726-152126521f49.png)
    - Solution:
![observableCallable1](https://user-images.githubusercontent.com/31788288/150937014-03eaab37-1d6f-4ef8-8ede-b4fd6acae512.png)
#### Single
    - Observable.just().first() will return Single obvervable
![Single](https://user-images.githubusercontent.com/31788288/150940852-9fb77316-4a40-4a3b-afd5-e3f81dcc6928.png)
#### Maybe
    - A given Maybe<T> will only emit 0 or 1 emissions. 
    - Maybe.just() can be used to create a Maybe emitting the single item
    - Maybe.empty() will create a Maybe that yields no emission
    - Observable.just().firstElement() will return Maybe observable
![Maybe](https://user-images.githubusercontent.com/31788288/150973027-48e80be2-f3af-456a-8b42-af1885a84446.png)
#### Completable
    - Completable.complete(): immediately call onComplete() without doing anything
    - Completable.fromRunnable(): execute the specified action before calling onComplete()
![Completable](https://user-images.githubusercontent.com/31788288/150973965-a56fc0d3-fb40-4ecc-8d57-6db4c4430702.png)
#### Disposing
    - the finite Observables that call onComplete() will typically dispose of themselves safely when they are done
    - But if you are working with infinite or long-running Observables, you likely will run into situations where you want to explicitly stop the emissions and dispose of everything associated with that subscription
![Disposing](https://user-images.githubusercontent.com/31788288/150982273-cbdd220e-3c51-46d6-bcdd-8bdb4d89409c.png)
    - Example:
![Disposing1](https://user-images.githubusercontent.com/31788288/150982465-84df9259-827d-4018-bbe5-41e452d451f4.png)
    - Handling a Disposable within an Observer
      - You may have noticed that Disposable is passed in the implementation of an Observer through the onSubscribe() method
      - it allows the Observer to have the ability to dispose of the subscription at any time
![Disposing2](https://user-images.githubusercontent.com/31788288/150983855-d6cfd4d0-53ba-468c-ac9f-ae4aaa1d1fce.png)
      - Note that passing an Observer to the subscribe() method will be void and not return a Disposable since it is assumed that the Observer will handle it
      - We can still handle disposable by using <b>ResourceObserver</b>
![Disposing3](https://user-images.githubusercontent.com/31788288/150984603-b40e685f-af24-43a2-bb45-f5415a588cc2.png)
    - Handling Disposal with Observable.create()
      - If your Observable.create() is returning a long-running or infinite Observable, you should ideally check the isDisposed() method of ObservableEmitter regularly, to see whether you should keep sending emissions. 
      - This prevents unnecessary work from being done if the subscription is no longer active.
![Disposing4](https://user-images.githubusercontent.com/31788288/150988743-ffe6ef0a-9b04-4099-b3ec-8a0711bbd52d.png)

#### CompositeDisposable
    - If you have several subscriptions that need to be managed and disposed of, it can be helpful to use CompositeDisposable
    - It implements Disposable, but it internally holds a collection of disposables, which you can add to and then dispose all at once
![Disposing4](https://user-images.githubusercontent.com/31788288/150986919-0b86d632-10bc-4626-97d4-ab0077fe15ec.png)



### The Observer Interface
![observerInterface](https://user-images.githubusercontent.com/31788288/150840495-a0e4e445-253b-4c9b-8fbc-cab6bb63c415.png)
  - When you call the subscribe() method on an Observable, an Observer is used to consume these three events by implementing its methods. Instead of specifying lambda arguments like we were doing earlier, we can implement an Observer and pass an instance of it to the subscribe() method. 
  - lambda expression
![observerInterfaceLambda](https://user-images.githubusercontent.com/31788288/150841815-6f2986e5-4e1f-4c40-9f1a-dce97ba2b355.png)
![observerInterfaceLambda1](https://user-images.githubusercontent.com/31788288/150842120-a93173d2-5fec-4332-869e-144f0bfff60f.png)

### Cold versus hot Observables
#### Cold Observables
  - Cold Observables are much like a music CD that can be replayed to each listener, so each person can hear all the tracks at any time. 
  - In the same manner, cold Observables will replay the emissions to each Observer, ensuring that all Observers get all the data. 
  - Most data- driven Observables are cold, and this includes the Observable.just() and Observable.fromIterable() factories.
  - Observable sources that emit finite datasets are usually cold.
![coldObservable](https://user-images.githubusercontent.com/31788288/150843438-b6294b9a-88c0-48c6-a319-c786c19c7612.png)
![coldObservableExample](https://user-images.githubusercontent.com/31788288/150844307-4a78a400-ab6b-47bf-acb2-5c0910bc4704.png)

#### Hot Observables
  - You just learned about the cold Observable, which works much like a music CD. 
  - A hot Observable is more like a radio station. It broadcasts the same emissions to all Observers at the same time. 
  - If an Observer subscribes to a hot Observable, receives some emissions, and then another Observer comes in afterwards, that second Observer will have missed those emissions. 
  - Just like a radio station, if you tune in too late, you will have missed that song.
  - Logically, hot Observables often represent events rather than finite datasets. The events can carry data with them, but there is a time-sensitive component where late observers can miss previously emitted data.

##### ConnectableObservable
  - it is a hot observable
  - Using ConnectableObservable to force each emission to go to all Observers simultaneously is known as <b>multicasting</b>
  - Multiple Observers normally result in multiple stream instances upstream, but using publish() to return ConnectableObservable consolidates all the upstream operations before publish() into a single stream.

## Basic Operators
  - operators themselves are Observers to the Observable they are called on
### Suppressing operators
#### filter()
#### take()
  - first overloaded method
    - One will take a specified number of emissions and then call onComplete() after it captures all of them
    - It will also dispose of the entire subscription so that no more emissions will occur
    - Note that if you receive fewer emissions than you specify in your take() function, it will simply emit what it does get and then call the onComplete() function
    - For instance, take(3) will emit the first three emissions and then call the onComplete() event
![take](https://user-images.githubusercontent.com/31788288/151034023-2976b1e1-2773-49c1-b5e4-25b93568e079.png)
  - second overloaded methods
    - The other overload will take emissions within a specific time duration and then call onComplete()
![take1](https://user-images.githubusercontent.com/31788288/151036876-4d93ee8d-245e-48a3-93ea-d378ca64593f.png)
#### takeLast()
  - will take the last specified number of emissions (or time duration) before the onComplete() function is called
  - it will internally queue emissions until its onComplete() function is called, and then it can logically identify and emit the last emissions
#### takeWhile() 
  - takes emissions while a condition derived from each emission is true
![takeWhile](https://user-images.githubusercontent.com/31788288/151037995-04dbfc06-efe0-4430-a58a-cd0e0bd9d114.png)
#### takeUntil()
  - It will keep taking emissions until that other Observable pushes an emission
#### skip()
  - It will ignore the specified number of emissions and then emit the ones that follow
![skip](https://user-images.githubusercontent.com/31788288/151037507-e37f9086-c6ce-4c4a-8ee5-98d41edb52cb.png)
  - there is also an overload accepting a time duration
#### skipLast()
  - will skip the last specified number of items (or time duration) before the onComplete() event is called
  - Just keep in mind that the skipLast() operator will queue and delay emissions until it confirms the last emissions in that scope
#### skipWhile()
  - It will keep skipping emissions while they qualify with a condition
![skipWhile](https://user-images.githubusercontent.com/31788288/151038227-5e5e754e-8447-46c7-b3ab-edaaecbe5f4f.png)
#### skipUntil()
  - it will keep skipping until the other Observable emits something
#### distinct()
  - will emit each unique emission, but it will suppress any duplicates that follow
  - Equality is based on hashCode()/equals() implementation of the emitted objects
  - if you have a wide, diverse spectrum of unique values, distinct() can use a bit of memory
  - Example 1:
![distinct](https://user-images.githubusercontent.com/31788288/151038803-0a6069ec-94c4-45f7-8a48-60d0bed2ab96.png)
  - Example 2:
![distinct1](https://user-images.githubusercontent.com/31788288/151041698-c0d375c6-b89f-4ece-a2fb-0c73db266044.png)
#### distinctUntilChanged()
  - will ignore duplicate consecutive emissions
  - It is a helpful way to ignore repetitions until they change.
  - Example 1:
![distinctUntilChanged](https://user-images.githubusercontent.com/31788288/151042299-ca1c95cf-33eb-4ab5-9860-ef17356a73a3.png)
  - Example 2:
![distinctUntilChanged1](https://user-images.githubusercontent.com/31788288/151042639-4fd23950-06b9-41ad-808c-7e73e3b34570.png)
#### elementAt()
  - You can get a specific emission by its index specified by a Long, starting at 0
  - After that item is found and emitted, onComplete() will be called and the subscription will be disposed of
![elementAt](https://user-images.githubusercontent.com/31788288/151042873-2a5dd2a7-53fd-4012-aaf0-76ffb6cac591.png)
#### elementAtOrError()
#### singleElement()
#### firstElement()
#### lastElement()

### Transforming operators 
#### map()
#### flatMap()
#### concatMap()
#### cast()
  - operator to cast each emission to a different type
  - Exp: `Observable<Object> items = Observable.just("Alpha", "Beta", "Gamma").cast(Object.class);`
#### startWith()
  - allows you to insert a T emission that precedes all the other emissions
![startWith](https://user-images.githubusercontent.com/31788288/151044531-46fdd096-e0ca-45c9-baa3-6643df31eaa2.png)
#### startWithArray()
  - want to start with more than one emission
![startWithArray](https://user-images.githubusercontent.com/31788288/151044781-12ae1a83-5f87-4206-bb60-037c786b32a1.png)
#### defaultIfEmpty()
  - we want to resort to a single emission if a given Observable comes out empty
![defaultIfEmpty](https://user-images.githubusercontent.com/31788288/151045196-3ec69ae7-4ba1-4034-a61a-2b3a8242ac92.png)
#### switchIfEmpty()
  - specifies a different Observable to emit values from if the source Observable is empty
![switchIfEmpty](https://user-images.githubusercontent.com/31788288/151045541-76621f95-1601-4cdd-aeac-dc3a1a895f52.png)
#### sorted()
  - If you have a finite Observable<T> emitting items that implement Comparable<T>, you can use sorted() to sort the emissions
  - Internally, it will collect all the emissions and then re-emit them in their sorted order
  - Example 1:
![sorted](https://user-images.githubusercontent.com/31788288/151046089-36f57e81-4682-4d32-bbee-665c1e026f99.png)
  - Example 2:
![sorted1](https://user-images.githubusercontent.com/31788288/151046665-5191a00e-c500-4c19-ad5f-2180d9023bc1.png)
#### delay()
  - We can postpone emissions
  - It will hold any received emissions and delay each one for the specified time period
![delay](https://user-images.githubusercontent.com/31788288/151046991-2d9c40b1-0d48-4e3a-b66e-1333faecc0f2.png)
  - For more advanced cases, you can pass another Observable as your delay() argument, and this will delay emissions until that other Observable emits something
#### delaySubscription()
  - will delay subscribing to the Observable preceding it rather than delaying each individual emission
#### repeat()
  - will repeat subscription upstream after onComplete() a specified number of times
  - If you do not specify a number, it will repeat infinitely
  - repeat() resubscribes when it receives onCompleted()
![repeat](https://user-images.githubusercontent.com/31788288/151047683-256e180e-47a5-4f56-a85f-47c838df83ba.png)
#### repeatUntil()
  - accepts a Boolean Supplier lambda argument and will continue repeating until it yields true
#### scan()
  - is a rolling aggregator
  - For every emission, you add it to an accumulation. Then, it will emit each incremental accumulation
  - Note that scan() is very similar to reduce()
  - Example 1:
![scan1](https://user-images.githubusercontent.com/31788288/151048460-c876c9d6-e5e3-412a-9d93-7e960deb8b0d.png)
  - Example 2: accumulator with initial value
![scan2](https://user-images.githubusercontent.com/31788288/151049022-46a440c7-a7db-4b3e-945e-35ca47f22f5c.png)

### Reducing operators 
  - take a series of emissions and consolidate them into a single emission
  - nearly all of these operators only work on a finite Observable that calls onComplete() because typically, we can consolidate only finite datasets
#### count()
![count](https://user-images.githubusercontent.com/31788288/151049357-a9c224b4-ccd7-4dfd-9eb6-84e687e76cfb.png)
#### reduce()
  - The reduce() operator is syntactically identical to scan(), but it only emits the final accumulation when the source calls onComplete()
  - Example 1:
![reduce](https://user-images.githubusercontent.com/31788288/151174570-dba6246c-bcc1-4340-9d5f-defcc1108900.png)
  - Example 2:
![reduce1](https://user-images.githubusercontent.com/31788288/151174791-5b7a9ad1-0198-42fd-91b6-b058626c90aa.png)
#### all()
  - verifies that each emission qualifies with a specified condition and return a Single<Boolean>
  - If you call all() on an empty Observable, it will emit true due to the principle of vacuous truth
![all](https://user-images.githubusercontent.com/31788288/151175283-bcc48c28-f0ff-4fd7-8500-41826f754661.png)
#### any()
  - check whether at least one emission meets a specific criterion and return a Single<Boolean>
  - If you call any() on an empty Observable, it will emit false due to the principle of vacuous truth
![any](https://user-images.githubusercontent.com/31788288/151175796-6165c928-6c1e-4361-a6ea-3f9f9f3ea2fe.png)
#### contains()
  - The contains() operator will check whether a specific element (based on the hashCode()/equals() implementation) ever emits from an Observable
![contains](https://user-images.githubusercontent.com/31788288/151176439-c7a8b53e-3235-45eb-9620-b2f2e0468cb1.png)
### Collection operators
  - Collection operators will accumulate all emissions into a collection such as a list or map and then emit that entire collection as a single emission
#### toList()
  - .toList() by default uses ArrayList
  - .toList(CopyOnWriteArrayList::new) will produce CopyOnWriteArrayList
![toList](https://user-images.githubusercontent.com/31788288/151176941-f8f49dde-2f66-4bbc-982f-1b585115c31f.png)
#### toSortedList()
  - This will collect the emissions into a list that sorts the items naturally based on their Comparator implementation
![toSortedList](https://user-images.githubusercontent.com/31788288/151178499-94031ab9-ecac-446b-8e2f-78669073c8f7.png)
#### toMap() 
  - will collect emissions into Map<K,T>, where K is the key type derived off a lambda Function<T,K> argument producing the key for each emission
  - .toMap(s -> s.charAt(0)) only key is provided
  - .toMap(s -> s.charAt(0), String::length) key and value both provided
  - .toMap(s -> s.charAt(0), String::length, ConcurrentHashMap::new) key, value and 
![toMap](https://user-images.githubusercontent.com/31788288/151178964-704cd1ef-6ed8-4084-a115-32657e64ba85.png)
#### toMultiMap()
![toMultiMap](https://user-images.githubusercontent.com/31788288/151181760-a5d706ea-fa53-4b59-8669-5cf54eadc73f.png)
#### collect()
  - there is no toSet() operator to collect emissions into a Set<T>, but you can quickly use collect() to effectively do this
  - Use collect() instead of reduce() when you are putting emissions into a mutable object, and you need a new mutable object seed each time
  - Example 1:
![collect](https://user-images.githubusercontent.com/31788288/151182739-4a93b831-de58-49e7-b05f-e7d58530309f.png)
  - Example 2:
![collect1](https://user-images.githubusercontent.com/31788288/151183374-eafa90e5-d757-460c-b272-1fd7f74277c6.png)

### Error-recovery operators 
  - we want to intercept exceptions before they get to the Observer and attempt some form of recovery
  - We cannot necessarily pretend that the error never happened and expect emissions to resume
  - but we can attempt re-subscribing or switch to an alternate source Observable
  - Example 1:
![ErrorRecovery](https://user-images.githubusercontent.com/31788288/151192968-ab83d85c-7568-414e-b105-6ebaa4768d3e.png)
#### onErrorReturnItem()
  - When you want to resort to a default value when an exception occurs
```
import io.reactivex.Observable;
            public class Launcher {
                  public static void main(String[] args) {
                    Observable.just(5, 2, 4, 0, 3, 2, 8)
                      .map(i -> 10 / i)
                      .onErrorReturnItem(-1)
                      .subscribe(i -> System.out.println("RECEIVED: " + i),
                       e -> System.out.println("RECEIVED ERROR: " + e)
                      ); }
}
The output of the preceding code snippet is as follows:
            RECEIVED: 2
            RECEIVED: 5
            RECEIVED: 2
            RECEIVED: -1
```
#### onErrorReturn()
  - The placement of onErrorReturn() matters. 
  - If we put it before the map() operator, the error would not be caught because it happened after onErrorReturn()
  - To intercept the emitted error, it must be downstream from where the error occurred.
```
import io.reactivex.Observable;
            public class Launcher {
                  public static void main(String[] args) {
                    Observable.just(5, 2, 4, 0, 3, 2, 8)
                      .map(i -> 10 / i)
                      .onErrorReturn(e -> - 1)
                      .subscribe(i -> System.out.println("RECEIVED: " + i),
                      e -> System.out.println("RECEIVED ERROR: " + e)
                     ); }
}
```
#### onErrorResumeNext()
  - accepts another Observable as a parameter to emit potentially multiple values, not a single value, in the event of an exception
```

            import io.reactivex.Observable;
            public class Launcher {
            public static void main(String[] args) {
              Observable.just(5, 2, 4, 0, 3, 2, 8)
                .map(i -> 10 / i)
                .onErrorResumeNext(Observable.just(-1).repeat(3))
                .subscribe(i -> System.out.println("RECEIVED: " + i),
                e -> System.out.println("RECEIVED ERROR: " + e)
              ); }


The output of the preceding code snippet is as follows:
            RECEIVED: 2
            RECEIVED: 5
            RECEIVED: 2
            RECEIVED: -1
            RECEIVED: -1
            RECEIVED: -1
```
```
        import io.reactivex.Observable;
            public class Launcher {
                  public static void main(String[] args) {
                    Observable.just(5, 2, 4, 0, 3, 2, 8)
                      .map(i -> 10 / i)
                      .onErrorResumeNext(Observable.empty())
                      .subscribe(i -> System.out.println("RECEIVED: " + i),
                      e -> System.out.println("RECEIVED ERROR: " + e)
         ); }
The output of the preceding code snippet is as follows:
            RECEIVED: 2
            RECEIVED: 5
            RECEIVED: 2
```
#### retry()
  - It will re-subscribe to the preceding Observable and, hopefully, not have the error again
  - If you call retry() with no arguments, it will resubscribe an infinite number of times for each error
  - retry() resubscribes when it receives onError()
```
 import io.reactivex.Observable;
            public class Launcher {
                  public static void main(String[] args) {
                    Observable.just(5, 2, 4, 0, 3, 2, 8)
                      .map(i -> 10 / i)
                      .retry(2)
                      .subscribe(i -> System.out.println("RECEIVED: " + i),
                      e -> System.out.println("RECEIVED ERROR: " + e)
            ); }
The output of the preceding code snippet is as follows:
            RECEIVED: 2
            RECEIVED: 5
            RECEIVED: 2
            RECEIVED: 2
            RECEIVED: 5
            RECEIVED: 2
            RECEIVED: 2
            RECEIVED: 5
            RECEIVED: 2
            RECEIVED ERROR: java.lang.ArithmeticException: / by zero

```
#### retryUntil()
#### retryWhen()
  - supports advanced composition for tasks such as delaying retries

### Action operators (doOn operators)
  - helpful operators that can assist in debugging as well as getting visibility into an Observable chain 
#### doOnNext()
  - allows you to peek at each emission coming out of an operator and going into the next
  - This operator does not affect the operation or transform the emissions in any way
```
import io.reactivex.Observable;
            public class Launcher {
                  public static void main(String[] args) {
                    Observable.just("Alpha", "Beta", "Gamma", "Delta",
            "Epsilon")
                     .doOnNext(s -> System.out.println("Processing: " + s))
                     .map(String::length)
                     .subscribe(i -> System.out.println("Received: " + i));
           } }
The output of the preceding code snippet is as follows:
            Processing: Alpha
            Received: 5
            Processing: Beta
            Received: 4
            Processing: Gamma
            Received: 5
            Processing: Delta
            Received: 5
            Processing: Epsilon
            Received: 7
```
#### doAfterNext()
  - performs the action after the emission is passed downstream rather than before
#### doOnComplete()
  - fire off an action when onComplete() is called at the point in the Observable chain
```
           import io.reactivex.Observable;
            public class Launcher {
                  public static void main(String[] args) {
                    Observable.just("Alpha", "Beta", "Gamma", "Delta",
            "Epsilon")
                      .doOnComplete(() -> System.out.println("Source is done
                        emitting!"))
                      .map(String::length)
                      .subscribe(i -> System.out.println("Received: " + i));
                 }
            }
The output of the preceding code snippet is as follows:
            Received: 5
            Received: 4
            Received: 5
            Received: 5
            Received: 7
            Source is done emitting!
```
#### doOnError()
  - peek at the error being emitted up the chain, and you can perform an action with it
```
 import io.reactivex.Observable;
            public class Launcher {
                  public static void main(String[] args) {
                    Observable.just(5, 2, 4, 0, 3, 2, 8)
                      .doOnError(e -> System.out.println("Source failed!"))
                      .map(i -> 10 / i)
                      .doOnError(e -> System.out.println("Division failed!"))
                      .subscribe(i -> System.out.println("RECEIVED: " + i),
                      e -> System.out.println("RECEIVED ERROR: " + e)
                      );
              } }
The output of the preceding code snippet is as follows:
            RECEIVED: 2
            RECEIVED: 5
            RECEIVED: 2
            Division failed!
            RECEIVED ERROR: java.lang.ArithmeticException: / by zero
```
#### doOnEach()
  - can specify all three actions for onNext(), onComplete(), and onError()
#### doOnTerminate()
  - fires for an onComplete() or onError() event
#### doOnSubscribe() 
  - fires a specific Consumer<Disposable> the moment subscription occurs at that point in the Observable chain
  - It provides access to the Disposable in case you want to call dispose() in that action
#### doOnDispose()
  - perform a specific action when disposal is executed at that point in the Observable chain
  - can fire multiple times for redundant disposal requests or not at all if it is not disposed of in some form or another
```
            import io.reactivex.Observable;
            public class Launcher {
                  public static void main(String[] args) {
                    Observable.just("Alpha", "Beta", "Gamma", "Delta",
            "Epsilon")
                      .doOnSubscribe(d -> System.out.println("Subscribing!"))
                      .doOnDispose(() -> System.out.println("Disposing!"))
                      .subscribe(i -> System.out.println("RECEIVED: " + i));
            } }
The output of the preceding code snippet is as follows:
            Subscribing!
            RECEIVED: Alpha
            RECEIVED: Beta
            RECEIVED: Gamma
            RECEIVED: Delta
            RECEIVED: Epsilon
            Disposing!
```
#### doFinally()
  - fire after either onComplete() or onError() is called or disposed of by the downstream
#### doOnSuccess()
  - Maybe and Single types do not have an onNext() event but rather an onSuccess() operator to pass a single emission
```
import io.reactivex.Observable;
            public class Launcher {
                  public static void main(String[] args) {
                    Observable.just(5, 3, 7, 10, 2, 14)
                      .reduce((total, next) -> total + next)
                      .doOnSuccess(i -> System.out.println("Emitting: " + i))
                      .subscribe(i -> System.out.println("Received: " + i));
            } }
The output of the preceding code snippet is as follows:
            Emitting: 41
            Received: 41

```

## Combining Observables

### Merging 
  - two or more Observable<T> instances and merging them into one Observable<T>
  - This merged Observable<T> will subscribe to all of its merged sources simultaneously
  - making it effective for merging both finite and infinite Observables
#### merge()
  - will take two or more Observable<T> sources emitting the same type T and then consolidate them into a single Observable<T>
  - order of emission is not guaranteed 
```
 import io.reactivex.Observable;
            public class Launcher {
                  public static void main(String[] args) {
                    Observable<String> source1 =
                      Observable.just("Alpha", "Beta", "Gamma", "Delta", "Epsilon");
                    Observable<String> source2 =
                      Observable.just("Zeta", "Eta", "Theta");
                    Observable.merge(source1, source2)
                          .subscribe(i -> System.out.println("RECEIVED: " + i));
             } }
The output of the preceding program is as follows:
RECEIVED: Alpha
RECEIVED: Beta
RECEIVED: Gamma
RECEIVED: Delta
RECEIVED: Epsilon
RECEIVED: Zeta
RECEIVED: Eta
RECEIVED: Theta
```
#### mergeWith()
  - order of emission is not guaranteed 
```
              source1.mergeWith(source2)
              .subscribe(i -> System.out.println("RECEIVED: " + i));
```
#### mergeArray()
  - If you have more than four Observable<T> sources
```
            import io.reactivex.Observable;
            public class Launcher {
                  public static void main(String[] args) {
                    Observable<String> source1 =
                      Observable.just("Alpha", "Beta");
                    Observable<String> source2 =
                      Observable.just("Gamma", "Delta");
                    Observable<String> source3 =
                      Observable.just("Epsilon", "Zeta");
                    Observable<String> source4 =
                      Observable.just("Eta", "Theta");
                    Observable<String> source5 =
                      Observable.just("Iota", "Kappa");
                    Observable.mergeArray(source1, source2, source3, source4, source5)
                           .subscribe(i -> System.out.println("RECEIVED: " + i));
            } }

 The output of the preceding code is as follows:
            RECEIVED: Alpha
            RECEIVED: Beta
            RECEIVED: Gamma
            RECEIVED: Delta
            RECEIVED: Epsilon
            RECEIVED: Zeta
            RECEIVED: Eta
            RECEIVED: Theta
            RECEIVED: Iota
            RECEIVED: Kappa
```
#### flatMap()
  - performs a dynamic Observable.merge() by taking each emission and mapping it to an Observable. Then, it merges the emissions from the resulting Observables into a single stream
  - map one emission to many emissions
```
            import io.reactivex.Observable;
            public class Launcher {
                  public static void main(String[] args) {
                    Observable<String> source =
                      Observable.just("Alpha", "Beta", "Gamma", "Delta",
                         "Epsilon");
                    source.flatMap(s -> Observable.fromArray(s.split("")))
                      .subscribe(System.out::println);
            } }
The output of the preceding code is as follows:
            A
            l
            p
            h
            a
            B
            e
            t
            a
            G
            a
            m
            m
            ...
```
### Concatenation
  - it will fire elements of each provided Observable sequentially and in the order specified
  - It will not move on to the next Observable until the current one calls onComplete()
  - This makes it great to ensure that merged Observables fire their emissions in a guaranteed order
  - it is often a poor choice for infinite Observables
  - You should prefer concatenation when you want to guarantee that Observables fire their emissions in order. If you do not care about ordering, prefer merging instead.
  - We can also use take() operators to make infinite Observables finite.
#### concat()
  - equivalent to Observable.merge()
  - It will combine the emissions of multiple Observables, but will fire each one sequentially
  - only move to the next after onComplete() is called
```
            import io.reactivex.Observable;
            public class Launcher {
                  public static void main(String[] args) {
                    Observable<String> source1 =
                      Observable.just("Alpha", "Beta", "Gamma", "Delta",
                          "Epsilon");
                    Observable<String> source2 =
                      Observable.just("Zeta", "Eta", "Theta");
                    Observable.concat(source1, source2)
                      .subscribe(i -> System.out.println("RECEIVED: " + i));
            } }
The output of the preceding code is as follows:
            RECEIVED: Alpha
            RECEIVED: Beta
            RECEIVED: Gamma
            RECEIVED: Delta
            RECEIVED: Epsilon
            RECEIVED: Zeta
            RECEIVED: Eta
            RECEIVED: Theta
```
#### concatWith()
```
source1.concatWith(source2)
         .subscribe(i -> System.out.println("RECEIVED: " + i));
```
#### Observable.concatArray()
#### concatMap()
  - it is like flatMap() but maintains order 
### Ambiguous 
#### Observable.amb()
  - accept an Iterable<Observable<T>> and emit the emissions of the first Observable that emits, while the others are disposed of
  - This is helpful when you have multiple sources for the same data or events and you want the fastest one to win
```
import io.reactivex.Observable;
            import java.util.Arrays;
            import java.util.concurrent.TimeUnit;
            public class Launcher {
                public static void main(String[] args) {
                    //emit every second
                    Observable<String> source1 =
                            Observable.interval(1, TimeUnit.SECONDS)
                                    .take(2)
                                    .map(l -> l + 1) // emit elapsed seconds
                                    .map(l -> "Source1: " + l + " seconds");

                    //emit every 300 milliseconds
                    Observable<String> source2 = Observable.interval(300, TimeUnit.MILLISECONDS)
                            .map(l -> (l + 1) * 300) // emit elapsed milliseconds
                            .map(l -> "Source2: " + l + "milliseconds");

        
                    //emit Observable that emits first
                    Observable.amb(Arrays.asList(source1, source2))
                            .subscribe(i -> System.out.println("RECEIVED: " + i));
                        //keep application alive for 5 seconds
                        sleep(5000);
                    }
                    public static void sleep(long millis) {
                        try {
                        Thread.sleep(millis);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
} }

The output is as follows:
            RECEIVED: Source2: 300 milliseconds
            RECEIVED: Source2: 600 milliseconds
            RECEIVED: Source2: 900 milliseconds
            RECEIVED: Source2: 1200 milliseconds
            RECEIVED: Source2: 1500 milliseconds
            RECEIVED: Source2: 1800 milliseconds
            RECEIVED: Source2: 2100 milliseconds
            ...

```
#### ambWith()
```
            //emit Observable that emits first
            source1.ambWith(source2)
               .subscribe(i -> System.out.println("RECEIVED: " + i));
```
#### Observable.ambArray()
### Zipping 
#### Observable.zip
  - allows you to take an emission from each Observable source and combine it into a single emission
  - Each Observable can emit a different type, but you can combine these different emitted types into a single emission
  - If one Observable calls onComplete() and the other still has emissions waiting to get paired, those emissions will simply drop, since they have nothing to couple with
  - You can pass up to nine Observable instances
  - Note that if one or more sources are producing emissions faster than another, zip() will queue up those rapid emissions as they wait on the slower source to provide emissions. This could cause undesirable performance issues as each source queues in memory
  - 
```

            import io.reactivex.Observable;
            public class Launcher {
                public static void main(String[] args) {
                    Observable<String> source1 =
                            Observable.just("Alpha", "Beta", "Gamma", "Delta",
            "Epsilon");
                    Observable<Integer> source2 = Observable.range(1,6);
                    Observable.zip(source1, source2, (s,i) -> s + "-" + i)
                        .subscribe(System.out::println);
             } }
The output is as follows:
            Alpha-1
            Beta-2
            Gamma-3
            Delta-4
            Epsilon-5
```
#### zipWith()
```
         source1.zipWith(source2, (s,i) -> s + "-" + i)
```
#### zipArray()
#### Observable.zipIterable()
  - Boolean delayError argument to delay errors until all sources terminate
  - int bufferSize to hint an expected number of elements from each source for queue size optimization
### Combine latest 
#### Observable.combineLatest()
  - similar to zip(), but for every emission that fires from one of the sources, it will immediately couple up with the latest emission from every other source
  - It will not queue up unpaired emissions for each source, but rather cache and pair the latest one
  - helpful in combining UI inputs, as previous user inputs are frequently irrelevant and only the latest is of concern
```
            import io.reactivex.Observable;
            import java.util.concurrent.TimeUnit;
            public class Launcher {
                public static void main(String[] args) {
                    Observable<Long> source1 =
                            Observable.interval(300, TimeUnit.MILLISECONDS);
                    Observable<Long> source2 =
                            Observable.interval(1, TimeUnit.SECONDS);
                    Observable.combineLatest(source1, source2,
                                (l1,l2) -> "SOURCE 1: " + l1 + " SOURCE 2: " + l2)
                                .subscribe(System.out::println);
                    sleep(3000);
                    }
                public static void sleep(long millis) {
                        try {
                        Thread.sleep(millis);
                } catch (InterruptedException e) {
                        e.printStackTrace();
                }
             } }
The output is as follows:
            SOURCE 1: 2  SOURCE 2: 0
            SOURCE 1: 3  SOURCE 2: 0
            SOURCE 1: 4  SOURCE 2: 0
            SOURCE 1: 5  SOURCE 2: 0
            SOURCE 1: 5  SOURCE 2: 1
            SOURCE 1: 6  SOURCE 2: 1
            SOURCE 1: 7  SOURCE 2: 1
            SOURCE 1: 8  SOURCE 2: 1
            SOURCE 1: 9  SOURCE 2: 1
            SOURCE 1: 9  SOURCE 2: 2
```
#### withLatestFrom()
  - It will map each T emission with the latest values from other Observables and combine them, but it will only take one emission from each of the other Observables
```
            import io.reactivex.Observable;
            import java.util.concurrent.TimeUnit;
            public class Launcher {
                public static void main(String[] args) {
                    Observable<Long> source1 =
                            Observable.interval(300, TimeUnit.MILLISECONDS);
                    Observable<Long> source2 =
                            Observable.interval(1, TimeUnit.SECONDS);
                    source2.withLatestFrom(source1,
                                (l1,l2) -> "SOURCE 2: " + l1 + " SOURCE 1: " + l2
                    ) .subscribe(System.out::println);
                        sleep(3000);
                    }
                    public static void sleep(long millis) {
                        try {
                            Thread.sleep(millis);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    } }
}
The output is as follows:
            SOURCE 2: 0  SOURCE 1: 2
            SOURCE 2: 1  SOURCE 1: 5
            SOURCE 2: 2  SOURCE 1: 9
```

### Grouping
#### groupBy()
  - group emissions by a specified key into separate Observables
  - return an Observable<GroupedObservable<K,T>>
```
            import io.reactivex.Observable;
            import io.reactivex.observables.GroupedObservable;
            public class Launcher {
                public static void main(String[] args) {
                    Observable<String> source =
                            Observable.just("Alpha", "Beta", "Gamma", "Delta",
                                    "Epsilon");
                    Observable<GroupedObservable<Integer,String>> byLengths =
                                source.groupBy(s -> s.length());
                   byLengths.flatMapSingle(grp -> grp.toList())
                           .subscribe(System.out::println);
} }
The output is as follows:
            [Beta]
            [Alpha, Gamma, Delta]
            [Epsilon]
```
```
            import io.reactivex.Observable;
            import io.reactivex.observables.GroupedObservable;
            public class Launcher {
                public static void main(String[] args) {
                    Observable<String> source =
                            Observable.just("Alpha", "Beta", "Gamma", "Delta",
                                  "Epsilon");
                    Observable<GroupedObservable<Integer,String>> byLengths =
                            source.groupBy(s -> s.length());
                    byLengths.flatMapSingle(grp ->
                        grp.reduce("",(x,y) -> x.equals("") ? y : x + ", " + y)
                                    .map(s -> grp.getKey() + ": " + s)
                    ).subscribe(System.out::println);
            } }
The output is as follows:
            4: Beta
            5: Alpha, Gamma, Delta
            7: Epsilon
```

## Multicasting, Replaying, and Caching
### Understanding multicasting
#### ConnectableObservable 
  - Using ConnectableObservable will force emissions from the source to become hot, pushing a single stream of emissions to all Observers at the same time rather than giving a separate stream to each Observer
  - This idea of stream consolidation is known as multicasting
  - Problem:
```
            import io.reactivex.Observable;
            public class Launcher {
                public static void main(String[] args) {
                    Observable<Integer> threeIntegers  = Observable.range(1,3);
                    threeIntegers.subscribe(i -> System.out.println("Observer
                                 One: " + i));
                    threeIntegers.subscribe(i -> System.out.println("Observer
                                 Two: " + i));
} }
The output is as follows:
            Observer One: 1
            Observer One: 2
            Observer One: 3
            Observer Two: 1
            Observer Two: 2
            Observer Two: 3
```
  - Solution:
```
            import io.reactivex.Observable;
            import io.reactivex.observables.ConnectableObservable;
            public class Launcher {
                public static void main(String[] args) {
                    ConnectableObservable<Integer> threeIntegers =
                            Observable.range(1, 3).publish();
                    threeIntegers.subscribe(i -> System.out.println("Observer
                             One: " + i));
                    threeIntegers.subscribe(i -> System.out.println("Observer
                             Two: " + i));
                    threeIntegers.connect();
                }
}
The output is as follows:
            Observer One: 1
            Observer Two: 1
            Observer One: 2
            Observer Two: 2
            Observer One: 3
            Observer Two: 3
```
![multicasting](https://user-images.githubusercontent.com/31788288/151607893-765b9d33-b316-4e7f-89ac-69199ed22216.png)
##### When to multicast
  - Multicasting is helpful in preventing redundant work being done by multiple Observers
  - instead makes all Observers subscribe to a single stream, at least to the point where they have operations in common
  - You may do this to increase performance, reducing memory and CPU usage
  - simply because your business logic requires pushing the same emissions to all Observers
  - Data-driven cold Observables should only be multicast when you are doing so for performance reasons and have multiple Observers receiving the same data simultaneously
  - Remember that multicasting creates hot ConnectableObservables, and you have to be careful and time the connect() call so data is not missed by Observers
  - It is not necessary to multicast when there is only a single Observer
### Automatic connection 
  - here are convenient operators that automatically call connect() for you
  - dynamically connect can backfire if you are not careful, as emissions can be missed by Observers
#### ConnectableObservable.autoConnect()
  - autoConnect() will return an Observable<T> that will automatically call connect() after a specified number of Observers are subscribed
  - if you pass no argument for numberOfSubscribers, it will default to 1
  - If you pass 0 to autoConnect() for the numberOfSubscribers argument, it will start firing immediately and not wait for any Observers
```
            import io.reactivex.Observable;
            import java.util.concurrent.ThreadLocalRandom;
            public class Launcher {
                public static void main(String[] args) {
                    Observable<Integer> threeRandoms = Observable.range(1,3)
                            .map(i -> randomInt())
                            .publish()
                            .autoConnect(2);
                    //Observer 1 - print each random integer
                    threeRandoms.subscribe(i -> System.out.println("Observer 1:" + i));

                   //Observer 2 - sum the random integers, then print
                    threeRandoms.reduce(0, (total,next) -> total + next)
                    .subscribe(i -> System.out.println("Observer 2: " +  i)); 
                }

                public static int randomInt() {
                    return ThreadLocalRandom.current().nextInt(100000);
            } }
The output is as follows:
            Observer 1: 83428
            Observer 1: 77336
            Observer 1: 64970
            Observer 2: 225734
```
#### refCount()
  - The refCount() operator on ConnectableObservable is similar to autoConnect(1)
  - But there is one important difference; when it has no Observers anymore, it will dispose of itself and start over when a new one comes in
  - It does not persist the subscription to the source when it has no more Observers, and when another Observer follows, it will essentially "start over"
```
            import io.reactivex.Observable;
            import java.util.concurrent.TimeUnit;
            public class Launcher {
                public static void main(String[] args) {
                        Observable<Long> seconds =
                        Observable.interval(1, TimeUnit.SECONDS)
                            .publish()
                            .refCount();
                        //Observer 1
                        seconds.take(5)
                                .subscribe(l -> System.out.println("Observer 1: " +  l));
                        sleep(3000);
                        //Observer 2
                        seconds.take(2)
                                .subscribe(l -> System.out.println("Observer 2: " +l));
                        sleep(3000);
                        //there should be no more Observers at this point

                        //Observer 3
                        seconds.subscribe(l -> System.out.println("Observer 3: " +l));
                       
                        sleep(3000);
                        }
                 public static void sleep(long millis) {
                        try {
                            Thread.sleep(millis);
                        } catch (InterruptedException e) {
                            e.printStackTrace();
                 }
              } }
The output is as follows:
            Observer 1: 0
            Observer 1: 1
            Observer 1: 2
            Observer 1: 3
            Observer 2: 3
            Observer 1: 4
            Observer 2: 4
            Observer 3: 0
            Observer 3: 1
            Observer 3: 2
```
#### share()
  - alias for publish().refCount() using the share() operator
```
                    Observable<Long> seconds =
                    Observable.interval(1, TimeUnit.SECONDS).share();
```
### Replaying and caching 
#### Replaying
  - powerful way to hold onto previous emissions within a certain scope and re-emit them when a new Observer comes in
  - Just note that this can get expensive with memory, as replay() will keep caching all emissions it receives
  - If the source is infinite or you only care about the last previous emissions, you might want to specify a bufferSize argument to limit only replaying a certain number of last emissions
  - example : replay(2)
```
            import io.reactivex.Observable;
            import java.util.concurrent.TimeUnit;
            public class Launcher {
                public static void main(String[] args) {
                        Observable<Long> seconds =
                                Observable.interval(1, TimeUnit.SECONDS)
                                    .replay()
                                    .autoConnect();
                        //Observer 1
                        seconds.subscribe(l -> System.out.println("Observer 1: " +  l));
                        sleep(3000);
                        //Observer 2
                        seconds.subscribe(l -> System.out.println("Observer 2: " + l));
                        sleep(3000);
                }
                public static void sleep(long millis) {
                    try {
                    Thread.sleep(millis);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
          } }
The output is as follows:
            Observer 1: 0
            Observer 1: 1
            Observer 1: 2
            Observer 2: 0
            Observer 2: 1
            Observer 2: 2
            Observer 1: 3
            Observer 2: 3
            Observer 1: 4
            Observer 2: 4
            Observer 1: 5
            Observer 2: 5
```
  - time based buffer
```
            import io.reactivex.Observable;
            import java.util.concurrent.TimeUnit;
            public class Launcher {
                public static void main(String[] args) {
                    Observable<Long> seconds =
                            Observable.interval(300, TimeUnit.MILLISECONDS)
                           .map(l -> (l + 1) * 300) // map to elapsed  milliseconds
                           .replay(1, TimeUnit.SECONDS)
                           .autoConnect();
                    //Observer 1
                    seconds.subscribe(l -> System.out.println("Observer 1: " + l));
                    sleep(2000);
                    //Observer 2
                    seconds.subscribe(l -> System.out.println("Observer 2: " + l));
                    sleep(1000);
                }
                public static void sleep(long millis) {
                    try {
                        Thread.sleep(millis);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
              } }
The output is as follows:
            Observer 1: 300
            Observer 1: 600
            Observer 1: 900
            Observer 1: 1200
            Observer 1: 1500
            Observer 1: 1800
            Observer 2: 1500
            Observer 2: 1800
            Observer 1: 2100
            Observer 2: 2100
            Observer 1: 2400
            Observer 2: 2400
            Observer 1: 2700
            Observer 2: 2700
            Observer 1: 3000
            Observer 2: 3000
```
  - count and time based both
```
 .replay(1, 1, TimeUnit.SECONDS)
```
#### Caching
  - When you want to cache all emissions indefinitely for the long term and do not need to control the subscription behavior to the source with ConnectableObservable
```
            import io.reactivex.Observable;
            public class Launcher {
                public static void main(String[] args) {
                    Observable<Integer> cachedRollingTotals =
                            Observable.just(6, 2, 5, 7, 1, 4, 9, 8, 3)
                                .scan(0, (total,next) -> total + next)
                                .cache();
                    cachedRollingTotals.subscribe(System.out::println);
                }
}
```
```
                Observable<Integer> cachedRollingTotals =
                    Observable.just(6, 2, 5, 7, 1, 4, 9, 8, 3)
                        .scan(0, (total,next) -> total + next)
                        .cacheWithInitialCapacity(9);
```
### Subjects
  - they are both an Observer and an Observable
  - acting as a proxy mulitcasting device (kind of like an event bus)
  - Erik Meijer, the creator of ReactiveX, described them as the "mutable variables of reactive programming"
#### PublishSubject
  - There are a couple implementations of Subject, which is an abstract type that implements both Observable and Observer
  - This means that you can manually call onNext(), onComplete(), and onError() on a Subject
  - Subjects act like magical devices that can bridge imperative programming with reactive programming
```
            import io.reactivex.subjects.PublishSubject;
            import io.reactivex.subjects.Subject;
            public class Launcher {
                public static void main(String[] args) {
                        Subject<String> subject = PublishSubject.create();
                        subject.map(String::length)
                                .subscribe(System.out::println);
                        subject.onNext("Alpha");
                        subject.onNext("Beta");
                        subject.onNext("Gamma");
                        subject.onComplete();
            } }
The output is as follows:
            5 
            4 
            5
```
#### When to use Subjects
  - More likely, you will use Subjects to eagerly subscribe to an unknown number of multiple source Observables and consolidate their emissions as a single Observable
  - Since Subjects are an Observer, you can pass them to a subscribe() method easily
  - This can be helpful in modularized code bases where decoupling between Observables and Observers takes place and executing Observable.merge() is not that easy
```
            import io.reactivex.Observable;
            import io.reactivex.subjects.PublishSubject;
            import io.reactivex.subjects.Subject;
            import java.util.concurrent.TimeUnit;
            public class Launcher {
                public static void main(String[] args) {
                    Observable<String> source1 =
                            Observable.interval(1, TimeUnit.SECONDS)
                                .map(l -> (l + 1) + " seconds");
                    Observable<String> source2 =
                            Observable.interval(300, TimeUnit.MILLISECONDS)
                                .map(l -> ((l + 1) * 300) + " milliseconds");
                    Subject<String> subject = PublishSubject.create();
                    subject.subscribe(System.out::println);
                    source1.subscribe(subject);
                    source2.subscribe(subject);
                    sleep(3000);
                }
                public static void sleep(long millis) {
                    try {
                        Thread.sleep(millis);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                }
 } }
The output is as follows:
            300 milliseconds
            600 milliseconds
            900 milliseconds
            1 seconds
            1200 milliseconds
            1500 milliseconds
            1800 milliseconds
            2 seconds
            2100 milliseconds
            2400 milliseconds
            2700 milliseconds
            3 seconds
            3000 milliseconds
```
  - I could use Observable.merge() to accomplish this
  - you may not have your Observable sources prepared in advance to put in Observable.merge()
  - Another note to make is that the first Observable to call onComplete() on Subject is going to cease other Observables from pushing their emissions, and downstream cancellation requests are ignored
  - This means that you will most likely use Subjects for infinite, event-driven (that is, user action-driven) Observables
#### When Subjects go wrong
  - Since Subjects are hot, executing the onNext() calls before the Observers are set up would result in these emissions being missed with our Subject
  - Subjects are not disposable either, as they have no public dispose() method and will not release their sources in the event that dispose() is called downstream
  - It is much better to keep data-driven sources like this cold and to multicast using publish() or replay() if you want to make them hot
  - below example will print nothing
```
import io.reactivex.subjects.PublishSubject;
            import io.reactivex.subjects.Subject;
            public class Launcher {
                public static void main(String[] args) {
                      Subject<String> subject = PublishSubject.create();
                      subject.onNext("Alpha");
                      subject.onNext("Beta");
                      subject.onNext("Gamma");
                      subject.onComplete();
                      subject.map(String::length)
                              .subscribe(System.out::println);
Output: nothing
 } }
```
#### Serializing Subjects (SerializedSubject)
  - the onSubscribe(), onNext(), onError(), and onComplete() calls are not threadsafe!
  - a good practice to adopt is to call toSerialized() on Subject to yield a safely serialized Subject implementation (backed by the private SerializedSubject)
```
            Subject<String> subject =
                    PublishSubject.<String>create().toSerialized();
```
#### BehaviorSubject
  - it will replay the last emitted item to each new Observer downstream
  - This is somewhat like putting replay(1).autoConnect() after a PublishSubject
  - This is somewhat like putting replay(1).autoConnect() after a PublishSubject, but it consolidates these operations into a single optimized Subject implementation that subscribes eagerly to the source
```
            import io.reactivex.subjects.BehaviorSubject;
            import io.reactivex.subjects.Subject;
            public class Launcher {
                public static void main(String[] args) {
                        Subject<String> subject =
                                BehaviorSubject.create();
                        subject.subscribe(s -> System.out.println("Observer 1: " + s));
                        subject.onNext("Alpha");
                        subject.onNext("Beta");
                        subject.onNext("Gamma");
                        subject.subscribe(s -> System.out.println("Observer 2: " + s)); 
                }
            }
The output is as follows:
            Observer 1: Alpha
            Observer 1: Beta
            Observer 1: Gamma
            Observer 2: Gamma
```
#### ReplaySubject
  - similar to PublishSubject followed by a cache() operator
  - It immediately captures emissions regardless of the presence of downstream Observers and optimizes the caching to occur inside the Subject itself
```
import io.reactivex.subjects.ReplaySubject;
            import io.reactivex.subjects.Subject;
            public class Launcher {
                public static void main(String[] args) {
                    Subject<String> subject =
                            ReplaySubject.create();
                    subject.subscribe(s -> System.out.println("Observer 1: " +  s));
                    subject.onNext("Alpha");
                    subject.onNext("Beta");
                    subject.onNext("Gamma");
                    subject.onComplete();
                    subject.subscribe(s -> System.out.println("Observer 2: " + s)); 
                 }
              }
The output is as follows:
            Observer 1: Alpha
            Observer 1: Beta
            Observer 1: Gamma
            Observer 2: Alpha
            Observer 2: Beta
            Observer 2: Gamma

```
#### AsyncSubject
  - it will only push the last value it receives, followed by an onComplete() event
```
            import io.reactivex.subjects.AsyncSubject;
            import io.reactivex.subjects.Subject;
            public class Launcher {
                public static void main(String[] args) {
                    Subject<String> subject =
                            AsyncSubject.create();
                    subject.subscribe(s ->
                            System.out.println("Observer 1: " + s),
                            Throwable::printStackTrace,
                            () -> System.out.println("Observer 1 done!") 
                       );
                    subject.onNext("Alpha");
                    subject.onNext("Beta");
                    subject.onNext("Gamma");
                    subject.onComplete();
                    subject.subscribe(s ->
                              System.out.println("Observer 2: " + s),
                              Throwable::printStackTrace,
                              () -> System.out.println("Observer 2 done!")
                      ); }
               }
The output is as follows:

            Observer 1: Gamma
            Observer 1 done!
            Observer 2: Gamma
            Observer 2 done!
```
#### UnicastSubject
  - it will buffer all the emissions it receives until an Observer subscribes to it, and then it will release all these emissions to the Observer and clear its cache
  - it will only work with one Observer and will throw an error for any subsequent ones
  - The benefit of UnicastSubject is that it clears its buffer, and consequently frees the memory used for that buffer, once it gets an Observer
```
            import io.reactivex.Observable;
            import io.reactivex.subjects.ReplaySubject;
            import io.reactivex.subjects.Subject;
            import io.reactivex.subjects.UnicastSubject;
            import java.util.concurrent.TimeUnit;
            public class Launcher {
                public static void main(String[] args) {
                    Subject<String> subject =
                            UnicastSubject.create();
                    Observable.interval(300, TimeUnit.MILLISECONDS)
                            .map(l -> ((l + 1) * 300) + " milliseconds")
                            .subscribe(subject);
                    sleep(2000);
                    subject.subscribe(s -> System.out.println("Observer 1: " + s));
                    sleep(2000);
                    }
                    public static void sleep(long millis) {
                        try {
                            Thread.sleep(millis);
                        } catch (InterruptedException e) {
                            e.printStackTrace();
                    } }
}
The output is as follows:
            Observer 1: 300 milliseconds
            Observer 1: 600 milliseconds
            Observer 1: 900 milliseconds
            Observer 1: 1200 milliseconds
            Observer 1: 1500 milliseconds
            Observer 1: 1800 milliseconds
            Observer 1: 2100 milliseconds
            Observer 1: 2400 milliseconds
            Observer 1: 2700 milliseconds
            Observer 1: 3000 milliseconds
            Observer 1: 3300 milliseconds
            Observer 1: 3600 milliseconds
            Observer 1: 3900 milliseconds
```

## Concurrency and Parallelization
  - Joshua Bloch's famous book Effective Java is an excellent resource 
  - Brian Goetz' Java Concurrency in Practice 
### subscribeOn()
  - suggests to the source to fire emissions on a specified Scheduler
  - Having multiple Observers to the same Observable with subscribeOn() will result in each one getting its own thread 
  - if you have multiple subscribeOn() calls on a given Observable chain, the top-most one, or the one closest to the source, will win and cause any subsequent ones to have no practical effect
  - If you want to read one or more data sources and wait for the response to come back, you will want to do that part on Schedulers.io() and will likely leverage subscribeOn() since that is the initial operation
```
            import io.reactivex.Observable;
            import io.reactivex.schedulers.Schedulers;
            import java.util.concurrent.ThreadLocalRandom;
            public class Launcher {
            public static void main(String[] args) {
                    Observable.just("Alpha", "Beta", "Gamma", "Delta","Epsilon")
                            .subscribeOn(Schedulers.computation())
                            .map(s -> intenseCalculation((s)))
                            .subscribe(System.out::println);
                    Observable.range(1,6)
                            .subscribeOn(Schedulers.computation())
                            .map(s -> intenseCalculation((s)))
                            .subscribe(System.out::println);
                    sleep(20000);
                }
                public static <T> T intenseCalculation(T value) {
                    sleep(ThreadLocalRandom.current().nextInt(3000));
                    return value;
                }
                public static void sleep(long millis) {
                    try {
                        Thread.sleep(millis);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                } }
             }
The output is as follows (yours may be different):
            1
            2
            Alpha
            3
            4
            Beta
            5
            Gamma
            Delta
            6
            Epsilon
```
  - Even operators and factories that combine multiple Observables, such as merge() and zip(), will safely combine emissions pushed by different threads
  - Being able to split and combine Observables happening on different threads is powerful and eliminates the pain points of callbacks
  - But having multiple threads can cause emissions to be produced faster than an Observer can consume them
  - This can overwhelm the program and memory can run out as backlogged emissions are cached by certain operators
```
            import io.reactivex.Observable;
            import io.reactivex.schedulers.Schedulers;
            import java.util.concurrent.ThreadLocalRandom;
            public class Launcher {
                public static void main(String[] args) {
                    Observable<String> source1 =
                            Observable.just("Alpha", "Beta", "Gamma", "Delta","Epsilon")
                            .subscribeOn(Schedulers.computation())
                            .map(s -> intenseCalculation((s)));
                    Observable<Integer> source2 =
                            Observable.range(1,6)
                            .subscribeOn(Schedulers.computation())
                            .map(s -> intenseCalculation((s)));
                    Observable.zip(source1, source2, (s,i) -> s + "-" + i)
                            .subscribe(System.out::println);
                    sleep(20000);
                }
                public static <T> T intenseCalculation(T value) {
                    sleep(ThreadLocalRandom.current().nextInt(3000));
                    return value;
                }
                public static void sleep(long millis) {
                    try {
                        Thread.sleep(millis);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                } }
             }
The output is as follows:
            Alpha-1
            Beta-2
            Gamma-3
            Delta-4
            Epsilon-5
```
### observeOn()
  - The observeOn() operator, however, will intercept emissions at that point in the Observable chain and switch them to a different Scheduler going forward
  - Unlike subscribeOn(), the placement of observeOn() matters
  - It will leave all operations upstream on the default or subscribeOn()-defined Scheduler, but will switch to a different Scheduler downstream
  - once you have that data, you may want to do intensive computations with it, and Scheduler.io() may no longer be appropriate. You will want to constrain these operations to a few threads that will fully utilize the CPU. Therefore, you use observeOn() to redirect data to Schedulers.computation()
  - You can actually use multiple observeOn() operators to switch Schedulers more than once
  - when you have a flow of 10,000 emissions or more, you will definitely want to use a Flowable (which supports backpressure) instead of an Observable
```
            import io.reactivex.Observable;
            import io.reactivex.schedulers.Schedulers;
            public class Launcher {
                public static void main(String[] args) {
                    //Happens on IO Scheduler
                    Observable.just("WHISKEY/27653/TANGO", "6555/BRAVO","232352/5675675/FOXTROT")
                          .subscribeOn(Schedulers.io())
                          .flatMap(s -> Observable.fromArray(s.split("/")))
                          //Happens on Computation Scheduler
                          .observeOn(Schedulers.computation())
                          .filter(s -> s.matches("[0-9]+"))
                          .map(Integer::valueOf)
                          .reduce((total, next) -> total + next)
                          .subscribe(i -> System.out.println("Received " + i + " on thread " + Thread.currentThread().getName()));

                    sleep(1000);
                }
                public static void sleep(int millis) {
                    try {
                        Thread.sleep(millis);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
         } }
The output is as follows:
            Received 5942235 on thread RxComputationThreadPool-1
```
### Example to use both subscribeOn and observeOn
```
            import io.reactivex.Observable;
            import io.reactivex.schedulers.Schedulers;
            import java.io.BufferedWriter;
            import java.io.File;
            import java.io.FileWriter;
            public class Launcher {
                public static void main(String[] args) {
                    //Happens on IO Scheduler
                    Observable.just("WHISKEY/27653/TANGO", "6555/BRAVO", "232352/5675675/FOXTROT")
                        .subscribeOn(Schedulers.io())
                        .flatMap(s -> Observable.fromArray(s.split("/")))
                        .doOnNext(s -> System.out.println("Split out " + s + " on thread " 
                                                  + Thread.currentThread().getName()))
                        //Happens on Computation Scheduler
                        .observeOn(Schedulers.computation())
                        .filter(s -> s.matches("[0-9]+"))
                        .map(Integer::valueOf)
                        .reduce((total, next) -> total + next)
                        .doOnSuccess(i -> System.out.println("Calculated sum " + i + " on thread "
                                                  + Thread.currentThread().getName()))
                        //Switch back to IO Scheduler
                        .observeOn(Schedulers.io())
                        .map(i -> i.toString())
                        .doOnSuccess(s -> System.out.println("Writing " + s + " to file on thread "
                                                  + Thread.currentThread().getName()))
                        .subscribe(s -> write(s,"/home/thomas/Desktop/output.txt"));
                        sleep(1000);
                }
                public static void write(String text, String path) {
                    BufferedWriter writer = null;
                    try {
                        //create a temporary file
                        File file = new File(path);
                        writer = new BufferedWriter(new FileWriter(file));
                        writer.append(text);
                    } catch (Exception e) {
                        e.printStackTrace();
                    } finally {
                        try {
                            writer.close();
                        } catch (Exception e) {
                        } }
                }
                public static void sleep(int millis) {
                    try {
                        Thread.sleep(millis);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
           } }
The output is as follows:
            Split out WHISKEY on thread RxCachedThreadScheduler-1
            Split out 27653 on thread RxCachedThreadScheduler-1
            Split out TANGO on thread RxCachedThreadScheduler-1
            Split out 6555 on thread RxCachedThreadScheduler-1
            Split out BRAVO on thread RxCachedThreadScheduler-1
            Split out 232352 on thread RxCachedThreadScheduler-1
            Split out 5675675 on thread RxCachedThreadScheduler-1
            Split out FOXTROT on thread RxCachedThreadScheduler-1
            Calculated sum 5942235 on thread RxComputationThreadPool-1
            Writing 5942235 to file on thread RxCachedThreadSchedule
```
### Understanding Schedulers
  - RxJava implements its own concurrency abstraction called Scheduler
#### Computation (Schedulers.computation())
  - you can get the global instance of by calling Schedulers.computation()
  - This will maintain a fixed number of threads based on the processor count available to your Java session, making it appropriate for computational tasks
  - When you are unsure, prefer the computation one by default
#### IO (Schedulers.io())
  - IO tasks such as reading and writing databases, web requests, and disk storage are less expensive on the CPU
  - often have idle time waiting for the data to be sent or come back
  - It will maintain as many threads as there are tasks and will dynamically grow, cache, and reduce the number of threads as needed
#### New thread (Schedulers.newThread())
  - return a Scheduler that does not pool threads at all
  - It will create a new thread for each Observer and then destroy the thread when it is done
  - This is different than Schedulers.io() because it does not attempt to persist and cache threads for reuse
  - This may be helpful in cases where you want to create, use, and then destroy a thread immediately so it does not take up memory
  - can run amok in complex applications (as can Schedulers.io()) 
  - create a high volume of threads, which could crash your application
```
Observable.just("Alpha", "Beta", "Gamma", "Delta", "Epsilon")
              .subscribeOn(Schedulers.newThread());
```
#### Single (Schedulers.single())
  - to run tasks sequentially on a single thread
  - This is backed by a single-threaded implementation appropriate for event looping
```
        Observable.just("Alpha", "Beta", "Gamma", "Delta", "Epsilon")
             .subscribeOn(Schedulers.single());
```
#### Trampoline (Schedulers.trampoline())
  -  It is just like default scheduling on the immediate thread, but it prevents cases of recursive scheduling where a task schedules a task while on the same thread
  - Instead of causing a stack overflow error, it will allow the current task to finish and then execute that new scheduled task afterward
#### ExecutorService (Schedulers.from(executor))
  - You can build a Scheduler off a standard Java ExecutorService
  - You may choose to do this in order to have more custom and fine-tuned control over your thread management policies
```
            import io.reactivex.Observable;
            import io.reactivex.Scheduler;
            import io.reactivex.schedulers.Schedulers;
            import java.util.concurrent.ExecutorService;
            import java.util.concurrent.Executors;
            public class Launcher {
                public static void main(String[] args) {
                    int numberOfThreads = 20;
                    ExecutorService executor =
                            Executors.newFixedThreadPool(numberOfThreads);
                    Scheduler scheduler = Schedulers.from(executor);
                    Observable.just("Alpha", "Beta", "Gamma", "Delta", "Epsilon")
                            .subscribeOn(scheduler)
                            .doFinally(executor::shutdown)
                            .subscribe(System.out::println);
} }
```
#### Starting and shutting down Schedulers
  - You can dispose the computation(), io(), newThread(), single(), and trampoline() Schedulers at any time by calling their shutdown() method
  - or all of them by calling Schedulers.shutdown()
  - You can also call their start() method, or Schedulersers.start(), to reinitialize the Schedulers so they can accept tasks again

### Parallelization
  - let's define it as processing multiple emissions at a time for a given Observable
  - secret to achieving parallelization is in the flatMap() operator, which is, in fact, a powerful concurrency operator
  - Problem : below will take roughly 17 seconds for serial processing
```
            import io.reactivex.Observable;
            import java.time.LocalTime;
            import java.util.concurrent.ThreadLocalRandom;
            public class Launcher {
                public static void main(String[] args) {
                   Observable.range(1,10)
                           .map(i -> intenseCalculation(i))
                           .subscribe(i -> System.out.println("Received " + i + " " + LocalTime.now()));
                }
                public static <T> T intenseCalculation(T value) {
                    sleep(ThreadLocalRandom.current().nextInt(3000));
                    return value;
                }

                public static void sleep(long millis) {
                    try {
                    Thread.sleep(millis);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
             } }
The output is as follows (yours will be different):
            Received 1 19:11:41.812
            Received 2 19:11:44.174
            Received 3 19:11:45.588
            Received 4 19:11:46.034
            Received 5 19:11:47.059
            Received 6 19:11:49.569
            Received 7 19:11:51.259
            Received 8 19:11:54.192
            Received 9 19:11:56.196
            Received 10 19:11:58.926
```
  - Solution: using flatMap, it will take only 3 seconds to complete
```
 import io.reactivex.Observable;
            import io.reactivex.schedulers.Schedulers;
            import java.time.LocalTime;
            import java.util.concurrent.ThreadLocalRandom;
            public class Launcher {
                public static void main(String[] args) {
                   Observable.range(1,10)
                           .flatMap(i -> Observable.just(i)
                                                   .subscribeOn(Schedulers.computation())
                                                   .map(i2 -> intenseCalculation(i2))
                           )
                           .subscribe(i -> System.out.println("Received " + i +
                                   + LocalTime.now() + " on thread "
                                   + Thread.currentThread().getName()));
                               sleep(20000);
                           }
                           public static <T> T intenseCalculation(T value) {
                               sleep(ThreadLocalRandom.current().nextInt(3000));
                               return value;
                           }
                           public static void sleep(long millis) {
                               try {
                                   Thread.sleep(millis);
                               } catch (InterruptedException e) {
                                   e.printStackTrace();
                           } }
           }
The output is as follows (yours will be different):
            Received 1 19:28:11.163 on thread RxComputationThreadPool-1
            Received 7 19:28:11.381 on thread RxComputationThreadPool-7
            Received 9 19:28:11.534 on thread RxComputationThreadPool-1
            Received 6 19:28:11.603 on thread RxComputationThreadPool-6
            Received 8 19:28:11.629 on thread RxComputationThreadPool-8
            Received 3 19:28:12.214 on thread RxComputationThreadPool-3
            Received 4 19:28:12.961 on thread RxComputationThreadPool-4
            Received 5 19:28:13.274 on thread RxComputationThreadPool-5
            Received 2 19:28:13.374 on thread RxComputationThreadPool-2
            Received 10 19:28:14.335 on thread RxComputationThreadPool-2
```
  -  Solution-2: without using Observable
```
            import io.reactivex.Observable;
            import io.reactivex.schedulers.Schedulers;
            import java.time.LocalTime;
            import java.util.concurrent.ThreadLocalRandom;
            import java.util.concurrent.atomic.AtomicInteger;
            public class Launcher {
                public static void main(String[] args) {
                   int coreCount = Runtime.getRuntime().availableProcessors();
                   AtomicInteger assigner = new AtomicInteger(0);
                   Observable.range(1,10)
                             .groupBy(i -> assigner.incrementAndGet() % coreCount)
                             .flatMap(grp -> grp.observeOn(Schedulers.io())
                                                .map(i2 -> intenseCalculation(i2))
                             )
                             .subscribe(i -> System.out.println("Received " + I + " "
                                     + LocalTime.now() + " on thread "
                                     + Thread.currentThread().getName()));
                   sleep(20000);
                }
                public static <T> T intenseCalculation(T value) {
                    sleep(ThreadLocalRandom.current().nextInt(3000));
                    return value;
                }
                public static void sleep(long millis) {
                    try {
                        Thread.sleep(millis);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                } }
            }
Here is the output (yours will be different):
            Received 8 20:27:03.291 on thread RxCachedThreadScheduler-8
            Received 6 20:27:03.446 on thread RxCachedThreadScheduler-6
            Received 5 20:27:03.495 on thread RxCachedThreadScheduler-5
            Received 4 20:27:03.681 on thread RxCachedThreadScheduler-4
            Received 7 20:27:03.989 on thread RxCachedThreadScheduler-7
            Received 2 20:27:04.797 on thread RxCachedThreadScheduler-2
            Received 1 20:27:05.172 on thread RxCachedThreadScheduler-1
            Received 9 20:27:05.327 on thread RxCachedThreadScheduler-1
            Received 10 20:27:05.913 on thread RxCachedThreadScheduler-2
            Received 3 20:27:05.957 on thread RxCachedThreadScheduler-3
```
### unsubscribeOn()
  - When you dispose an Observable, sometimes, that can be an expensive operation depending on the nature of the source
  - This can cause the thread that calls dispose() to become busy, as it will be doing all the work stopping an Observable subscription and disposing it
```

            import io.reactivex.Observable;
            import io.reactivex.disposables.Disposable;
            import io.reactivex.schedulers.Schedulers;
            import java.util.concurrent.TimeUnit;
            public class Launcher {
                public static void main(String[] args) {
                   Disposable d = Observable.interval(1, TimeUnit.SECONDS)
                           .doOnDispose(() -> System.out.println("Disposing on thread " 
                                              + Thread.currentThread().getName()))
                           .unsubscribeOn(Schedulers.io())
                           .subscribe(i -> System.out.println("Received " + i)); 
                   sleep(3000);
                   d.dispose();
                   sleep(3000);
                }
                public static void sleep(long millis) {
                    try {
                        Thread.sleep(millis);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
            } }
The output is as follows:
            Received 0
            Received 1
            Received 2
            Disposing on thread RxCachedThreadScheduler-1
```
## Switching, Throttling, Windowing, and Buffering
  - there are some operators that help cope with rapidly firing sources without using backpressure and are especially appropriate for situations where backpressure cannot be utilized
### Buffering 
#### buffer()
  - gather emissions within a certain scope and emit each batch as a list or another collection type
  - The scope can be defined by a fixed buffer sizing or a timing window that cuts off at intervals or even slices by the emissions of another Observable
##### Fixed-size buffering
```
            import io.reactivex.Observable;
            public class Launcher {
            public static void main(String[] args) {
                 Observable.range(1,50)
                           .buffer(8)
            } }
The output is as follows:
            [1, 2, 3, 4, 5, 6, 7, 8]
            [9, 10, 11, 12, 13, 14, 15, 16]
            [17, 18, 19, 20, 21, 22, 23, 24]
            [25, 26, 27, 28, 29, 30, 31, 32]
            [33, 34, 35, 36, 37, 38, 39, 40]
            [41, 42, 43, 44, 45, 46, 47, 48]
            [49, 50]
```
  - bufferSupplier
```
            import io.reactivex.Observable;
            import java.util.HashSet;
            public class Launcher {
                public static void main(String[] args) {
                    Observable.range(1,50)
                              .buffer(8, HashSet::new)
                              .subscribe(System.out::println);
            } }
```
  - skip
```
            import io.reactivex.Observable;
            public class Launcher {
                public static void main(String[] args) {
                    Observable.range(1,10)
                              .buffer(2, 3)
                              .subscribe(System.out::println);
 } }
The output is as follows:
            [1, 2]
            [4, 5]
            [7, 8]
            [10]
```
  - buffer items into a size of 3 but have skip of 1, you will get rolling buffers
```
            import io.reactivex.Observable;
            public class Launcher {
                public static void main(String[] args) {
                    Observable.range(1,10)
                              .buffer(3, 1)
                              .subscribe(System.out::println);
            } }
The output is as follows:
            [1, 2, 3]
            [2, 3, 4]
            [3, 4, 5]
            [4, 5, 6]
            [5, 6, 7]
            [6, 7, 8]
            [7, 8, 9]
            [8, 9, 10]
            [9, 10]
            [10]
```
##### Time-based buffering
  - buffer() at fixed time intervals by providing a long and TimeUnit
```
            import io.reactivex.Observable;
            import java.util.concurrent.TimeUnit;
            public class Launcher {
                public static void main(String[] args) {
                    Observable.interval(300, TimeUnit.MILLISECONDS)
                              .map(i -> (i + 1) * 300) // map to elapsed time
                              .buffer(1, TimeUnit.SECONDS)
                              .subscribe(System.out::println);
                    sleep(4000);
                }
                public static void sleep(int millis) {
                    try {
                        Thread.sleep(millis);
                    }
                    catch (InterruptedException e) {
                        e.printStackTrace();
                } }
            }
The output is as follows:
            [300, 600, 900]
            [1200, 1500, 1800]
            [2100, 2400, 2700]
            [3000, 3300, 3600, 3900]
```
  - timeskip
  - count argument to provide a maximum buffer size
  - his will result in a buffer emission at each time interval or when count is reached, whichever happens first
```
            import io.reactivex.Observable;
            import java.util.concurrent.TimeUnit;
            public class Launcher {
                public static void main(String[] args) {
                    Observable.interval(300, TimeUnit.MILLISECONDS)
                            .map(i -> (i + 1) * 300) // map to elapsed time
                            .buffer(1, TimeUnit.SECONDS, 2)
                            .subscribe(System.out::println);
                    sleep(5000);
                }
                public static void sleep(int millis) {
                    try {
                     Thread.sleep(millis);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
               }
            }
The output is as follows:
            [300, 600]
            [900]
            [1200, 1500]
            [1800]
            [2100, 2400]
            [2700]
            [3000, 3300]
            [3600, 3900]
            []
            [4200, 4500]
            [4800]
```
##### Boundary-based buffering
  - accepting another Observable as a boundary argument
  - It does not matter what type this other Observable emits
  - All that matters is every time it emits something, it will use the timing of that emission as the buffer cut-off
  - In other words, the arbitrary occurrence of emissions of another Observable will determine when to "slice" each buffer
```
            import io.reactivex.Observable;
            import java.util.concurrent.TimeUnit;
            public class Launcher {
                public static void main(String[] args) {
                    Observable<Long> cutOffs =
                            Observable.interval(1, TimeUnit.SECONDS);
                    Observable.interval(300, TimeUnit.MILLISECONDS)
                        .map(i -> (i + 1) * 300) // map to elapsed time
                        .buffer(cutOffs)
                        .subscribe(System.out::println);
                    sleep(5000);
                }
                public static void sleep(int millis) {
                    try {
                        Thread.sleep(millis);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
                }
             }
The output is as follows:
            [300, 600, 900]
            [1200, 1500, 1800]
            [2100, 2400, 2700]
            [3000, 3300, 3600, 3900]
            [4200, 4500, 4800]
```
### Windowing 
  - The window() operators are almost identical to buffer(), except that they buffer into other Observables rather than collections
  - This results in an Observable<Observable<T>> that emits Observables
  - Each Observable emission will cache emissions for each scope and then flush them once subscribed
  - much like the GroupedObservable from groupBy()
  - convenient to work with if you want to use operators to transform each <b>batch</b>
  - Just like buffer(), you can cut-off each batch using fixed sizing, a time interval, or a boundary from another Observable

#### Fixed-size windowing
```
            import io.reactivex.Observable;
            public class Launcher {
                public static void main(String[] args) {
                    Observable.range(1,50)
                              .window(8)
                              .flatMapSingle(obs -> obs.reduce("", (total,next) -> total
                                    + (total.equals("") ? "" : "|") + next))
                              .subscribe(System.out::println);
               }
            }
The output is as follows:
            1|2|3|4|5|6|7|8
            9|10|11|12|13|14|15|16
            17|18|19|20|21|22|23|24
            25|26|27|28|29|30|31|32
            33|34|35|36|37|38|39|40
            41|42|43|44|45|46|47|48
            49|50
```
  - skip
```
            import io.reactivex.Observable;
            public class Launcher {
                public static void main(String[] args) {
                    Observable.range(1,50)
                              .window(2, 3)
                              .flatMapSingle(obs -> obs.reduce("", (total,next) -> total
                                   + (total.equals("") ? "" : "|") + next))
                              .subscribe(System.out::println);
               } 
            }
The output is as follows:
            1|2
            4|5
            7|8
            10|11
            13|14
            16|17
            19|20
            22|23
            25|26
            28|29
            31|32
            34|35
            37|38
            40|41
            43|44
            46|47
            49|50
```
#### Time-based windowing
```
import io.reactivex.Observable;
            import java.util.concurrent.TimeUnit;
            public class Launcher {
                public static void main(String[] args) {
                    Observable.interval(300, TimeUnit.MILLISECONDS)
                         .map(i -> (i + 1) * 300) // map to elapsed time
                         .window(1, TimeUnit.SECONDS)
                         .flatMapSingle(obs -> obs.reduce("", (total, next) -> total
                               + (total.equals("") ? "" : "|") + next))
                         .subscribe(System.out::println);
                    sleep(5000);
                }
                public static void sleep(int millis) {
                    try {
                        Thread.sleep(millis);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                   }
                } 
            }
The output is as follows:
            300|600|900
            1200|1500|1800
            2100|2400|2700
            3000|3300|3600|3900
            4200|4500|4800

```
  - you can also specify count or timeshift arguments, just like its buffer() counterpart

#### Boundary-based windowing
```
 import io.reactivex.Observable;
            import java.util.concurrent.TimeUnit;
            public class Launcher {
                public static void main(String[] args) {
                    Observable<Long> cutOffs =
                            Observable.interval(1, TimeUnit.SECONDS);
                    Observable.interval(300, TimeUnit.MILLISECONDS)
                        .map(i -> (i + 1) * 300) // map to elapsed time
                        .window(cutOffs)
                        .flatMapSingle(obs -> obs.reduce("", (total, next) -> total
                            + (total.equals("") ? "" : "|") + next))
                        .subscribe(System.out::println);
                    sleep(5000);
                    }
                    public static void sleep(int millis) {
                        try {
                    Thread.sleep(millis);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
                } 
             }
The output is as follows:
            300|600|900
            1200|1500|1800
            2100|2400|2700
            3000|3300|3600|3900
            4200|4500|4800
```
### Throttling 
  - omits emissions when they occur rapidly
  - This is helpful when rapid emissions are assumed to be redundant or unwanted
  - use the <b>throttleLast()</b>, <b>throttleFirst()</b>, and <b>throttleWithTimeout()</b> operators to only let the first or last element in a rapid sequence of emissions through
  - Problem: The first source rapidly pushes 10 emissions within a second, the second pushes three within a second, and the third pushes two within four seconds
```
            import io.reactivex.Observable;
            import java.util.concurrent.TimeUnit;
            public class Launcher {
                public static void main(String[] args) {
                    Observable<String> source1 = Observable.interval(100,TimeUnit.MILLISECONDS)
                            .map(i -> (i + 1) * 100) // map to elapsed time
                            .map(i -> "SOURCE 1: " + i)
                            .take(10);
                    Observable<String> source2 = Observable.interval(300,TimeUnit.MILLISECONDS)
                            .map(i -> (i + 1) * 300) // map to elapsed time
                            .map(i -> "SOURCE 2: " + i)
                            .take(3);
                    Observable<String> source3 = Observable.interval(2000,TimeUnit.MILLISECONDS)
                            .map(i -> (i + 1) * 2000) // map to elapsed time
                            .map(i -> "SOURCE 3: " + i)
                            .take(2);
                    Observable.concat(source1, source2, source3)
                            .subscribe(System.out::println);
                    sleep(6000);
                }
                public static void sleep(int millis) {
                    try {
                        Thread.sleep(millis);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
               } 
            }
The output is as follows:
            SOURCE 1: 100
            SOURCE 1: 200
            SOURCE 1: 300
            SOURCE 1: 400
            SOURCE 1: 500
            SOURCE 1: 600
            SOURCE 1: 700
            SOURCE 1: 800
            SOURCE 1: 900
            SOURCE 1: 1000
            SOURCE 2: 300
            SOURCE 2: 600
            SOURCE 2: 900
            SOURCE 3: 2000
            SOURCE 3: 4000
```
#### throttleLast() / sample()
  - will only emit the last item at a fixed time interval
  - use throttleLast on above example
```
           Observable.concat(source1, source2, source3)
                     .throttleLast(1, TimeUnit.SECONDS)
                     .subscribe(System.out::println);
The output is as follows:
            SOURCE 1: 900
            SOURCE 2: 900
            SOURCE 3: 2000
```
```
           Observable.concat(source1, source2, source3)
                     .throttleLast(2, TimeUnit.SECONDS)
                     .subscribe(System.out::println);
The output is as follows:
            SOURCE 2: 900
            SOURCE 3: 2000
```
```
            Observable.concat(source1, source2, source3)
                      .throttleLast(500, TimeUnit.MILLISECONDS)
                      .subscribe(System.out::println);
The output is as follows:
            SOURCE 1: 400
            SOURCE 1: 900
            SOURCE 2: 300
            SOURCE 2: 900
            SOURCE 3: 2000
```
#### throttleFirst()
  - will emit the first item that occurs at every fixed time interval
```
           Observable.concat(source1, source2, source3)
                     .throttleFirst(1, TimeUnit.SECONDS)
                     .subscribe(System.out::println);
The output is as follows:
            SOURCE 1: 100
            SOURCE 2: 300
            SOURCE 3: 2000
            SOURCE 3: 4000
```
#### throttleWithTimeout() / debounce()
  - waiting for a "period of silence" where emissions stop for a moment
  - While emissions are firing rapidly, it will not emit anything until there is a "period of silence", and then it will push the last emission forward

##### throttleWithTimout() /  debounce()
  - accepts time interval arguments that specify how long a period of inactivity (which means no emissions are coming from the source) must be before the last emission can be pushed forward
```
            import io.reactivex.Observable;
            import java.util.concurrent.TimeUnit;
            public class Launcher {
                public static void main(String[] args) {
                    Observable<String> source1 = Observable.interval(100,TimeUnit.MILLISECONDS)
                            .map(i -> (i + 1) * 100) // map to elapsed time
                            .map(i -> "SOURCE 1: " + i)
                            .take(10);
                    Observable<String> source2 = Observable.interval(300,TimeUnit.MILLISECONDS)
                            .map(i -> (i + 1) * 300) // map to elapsed time
                            .map(i -> "SOURCE 2: " + i)
                            .take(3);
                    Observable<String> source3 = Observable.interval(2000,TimeUnit.MILLISECONDS)
                            .map(i -> (i + 1) * 2000) // map to elapsed time
                            .map(i -> "SOURCE 3: " + i)
                            .take(2);
                    Observable.concat(source1, source2, source3)
                            .throttleWithTimeout(1, TimeUnit.SECONDS)
                            .subscribe(System.out::println);
                    sleep(6000);
                }
                public static void sleep(int millis) {
                    try {
                        Thread.sleep(millis);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    } 
                }
           }
The output is as follows:
            SOURCE 2: 900
            SOURCE 3: 2000
            SOURCE 3: 4000
```
### Switching
#### switchMap()
  - feels like flatMap()
  - will emit from the latest Observable derived from the latest emission and dispose of any previous Observables that were processing
  - it allows you to cancel an emitting Observable and switch to a new one, preventing stale or redundant processing
```
            import io.reactivex.Observable;
            import java.util.concurrent.ThreadLocalRandom;
            import java.util.concurrent.TimeUnit;
            public class Launcher {
                public static void main(String[] args) {
                    Observable<String> items = Observable.just("Alpha", "Beta",
            "Gamma", "Delta", "Epsilon",
                            "Zeta", "Eta", "Theta", "Iota");
                    //delay each String to emulate an intense calculation
                    Observable<String> processStrings = items.concatMap(s ->
                            Observable.just(s)
                                    .delay(randomSleepTime(),TimeUnit.MILLISECONDS)
                    );
                    //run processStrings every 5 seconds, and kill each
            previous instance to start next
                    Observable.interval(5, TimeUnit.SECONDS)
                            .switchMap(i ->
                                    processStrings
                                            .doOnDispose(() ->
            System.out.println("Disposing! Starting next"))
                            ).subscribe(System.out::println);
                    //keep application alive for 20 seconds
                    sleep(20000);
                }
                public static int randomSleepTime() {
                    //returns random sleep time between 0 to 2000 milliseconds
                    return ThreadLocalRandom.current().nextInt(2000);
                }
                public static void sleep(int millis) {
                    try {
                        Thread.sleep(millis);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
         } }
The output is as follows (yours will be different):
            Alpha
            Beta
            Gamma
            Delta
            Epsilon
            Zeta
            Eta
            Disposing! Starting next
            Alpha
            Beta
            Gamma
            Delta
            Disposing! Starting next
            Alpha
            Beta
            Gamma
            Delta
            Disposing! Starting next
```
  - Again, switchMap() is just like flatMap() except that it will cancel any previous Observables that were processing and only chase after the latest one. This can be helpful in many situations to prevent redundant or stale work and is especially effective in user interfaces where rapid user inputs create stale requests. You can use it to cancel database queries, web requests, and other expensive tasks and replace it with a new task.
  - For switchMap() to work effectively, the thread pushing emissions into switchMap() cannot be occupied doing the work inside switchMap(). This means that you may have to use observeOn() or subscribeOn() inside switchMap() to do work on a different thread. If the operations inside switchMap() are expensive to stop (for instance, a database query using RxJava-JDBC), you might want to use unsubscribeOn() as well to keep the triggering thread from becoming occupied with disposal.
  - A neat trick you can do to cancel work within switchMap() (without providing new work immediately) is to conditionally yield Observable.empty(). This can be helpful to cancel a long-running or infinite process. 
##### Grouping keystrokes
  - We will wrap up this chapter by integrating most of what we learned and achieve a complex task: grouping keystrokes that happen in rapid succession to form strings without any delay! It can be helpful in user interfaces to immediately "jump" to items in a list based on what is being typed or perform auto-completion in some way. This can be a challenging task, but as we will see, it is not that difficult with RxJava.

## Flowables and Backpressure
## Transformers and Custom Operators
## Testing and Debugging
  - Testing with RxJava at first glance may not seem straightforward because RxJava declares behaviors rather than states
### blockingSubscribe()
  - Problem: Test fail because Observable.interval() is running on a computation thread
```
             import io.reactivex.Observable;
             import org.junit.Test;
             import java.util.concurrent.TimeUnit;
             import java.util.concurrent.atomic.AtomicInteger;
             import static org.junit.Assert.assertTrue;
             public class RxTest {
                 @Test
                 public void testBlockingSubscribe() {
                     AtomicInteger hitCount = new AtomicInteger();
                     Observable<Long> source = Observable.interval(1, TimeUnit.SECONDS)
                                                         .take(5);
                     source.subscribe(i -> hitCount.incrementAndGet());
                     assertTrue(hitCount.get() == 5);
                 }
             }
```
  - Solution:
```
             import io.reactivex.Observable;
             import org.junit.Test;
             import java.util.concurrent.TimeUnit;
             import java.util.concurrent.atomic.AtomicInteger;
             import static org.junit.Assert.assertTrue;
             public class RxTest {
                 @Test
                 public void testBlockingSubscribe() {
                     AtomicInteger hitCount = new AtomicInteger();
                     Observable<Long> source = Observable.interval(1, TimeUnit.SECONDS)
                                                         .take(5);
                     source.blockingSubscribe(i -> hitCount.incrementAndGet());
                     assertTrue(hitCount.get() == 5);
                 }
             }
```
### Blocking operators
  - These operators serve as an immediate proxy between the reactive world and the stateful one
  - blocking and waiting for results to be emitted, but returned in a non-reactive way
  - Even if the reactive operations are working on different threads, blocking operators will stop the declaring thread and make it wait for the results in a synchronized manner
#### blockingFirst()
  - stop the calling thread and make it wait for the first value to be emitted and returned
  - Note that the blockingFirst() operator will throw an error and fail the test if no emissions come through
  - you can provide a default value as an overload to blockingFirst() so it always has a value to fall back on
```
             import io.reactivex.Observable;
             import org.junit.Test;
             import static org.junit.Assert.assertTrue;
             public class RxTest {
                 @Test
                 public void testFirst() {
                     Observable<String> source =
                                  Observable.just("Alpha", "Beta", "Gamma", "Delta", "Zeta");
                     String firstWithLengthFour = source.filter(s -> s.length() == 4)
                                                        .blockingFirst();
                     assertTrue(firstWithLengthFour.equals("Beta"));
                 }
             }
```
#### blockingSingle()
  - expects only a single item to be emitted, but throws an error if there are more
#### blockingGet()
  - Maybe and Single do not have blockingFirst() since there can only be one element at most
```
             import io.reactivex.Observable;
             import org.junit.Test;
             import java.util.Arrays;
             import java.util.List;
             import static org.junit.Assert.assertTrue;
             public class RxTest {
                 @Test
                 public void testSingle() {
                          Observable<String> source =
                                  Observable.just("Alpha", "Beta", "Gamma", "Delta","Zeta");
                          List<String> allWithLengthFour = source.filter(s -> s.length() == 4)
                                                                 .toList()
                                                                 .blockingGet();
                         assertTrue(allWithLengthFour.equals(Arrays.asList("Beta","Zeta")));
                 }
             }
```
#### blockingLast()
  - This will block and return the last value to be emitted from an Observable or Flowable operation
  - blockingLast() will throw an error if no emissions occur, but you can specify an overload for a default value
```
             import io.reactivex.Observable;
             import org.junit.Test;
             import static org.junit.Assert.assertTrue;
             public class RxTest {
                 @Test
                 public void testLast() {
                     Observable<String> source =
                             Observable.just("Alpha", "Beta", "Gamma", "Delta","Zeta");
                     String lastWithLengthFour = source.filter(s -> s.length() == 4)
                             .blockingLast();
                     assertTrue(lastWithLengthFour.equals("Zeta"));
                 }
             }
```
#### blockingIterable()
  - it will provide the emissions as they become available through iterable<T>
```
             import io.reactivex.Observable;
             import org.junit.Test;
             import static org.junit.Assert.assertTrue;
             public class RxTest {
                 @Test
                 public void testIterable() {
                     Observable<String> source =
                             Observable.just("Alpha", "Beta", "Gamma", "Delta", "Zeta");
                     Iterable<String> allWithLengthFive = source.filter(s -> s.length() == 5)
                                                                .blockingIterable();
                         for (String s: allWithLengthFive) {
                             assertTrue(s.length() == 5);
                     } }
             }
```
#### blockingForEach()
  - This will block the declaring thread and wait for each emission to be processed before allowing the thread to continue
```
             import io.reactivex.Observable;
             import org.junit.Test;
             import static org.junit.Assert.assertTrue;
             public class RxTest {
                 @Test
                 public void testBlockingForEach() {
                          Observable<String> source = Observable.just("Alpha", "Beta", "Gamma", "Delta", "Zeta");
                          source.filter(s -> s.length() == 5)
                                  .blockingForEach(s -> assertTrue(s.length() == 5)); }
             }
```
#### blockingForEachWhile()
#### blockingNext()
  - The blockingNext() will return an iterable and block each iterator's next() request until the next value is provided
```
             import io.reactivex.Observable;
             import org.junit.Test;
             import java.util.concurrent.TimeUnit;

             public class RxTest {
                 @Test
                 public void testBlockingNext() {
                     Observable<Long> source =
                             Observable.interval(1, TimeUnit.MICROSECONDS)
                             .take(1000);
                     Iterable<Long> iterable = source.blockingNext();
                     for (Long i: iterable) {
                         System.out.println(i);
                 } }
             }
The output is as follows:
0 
6 
9 
11 
17 
23 
26
```
#### blockingLatest()
  - does not wait for the next value, but requests the last emitted value
  - Any values before that which were not captured are forgotten
```
             import io.reactivex.Observable;
             import org.junit.Test;
             import java.util.concurrent.TimeUnit;
             public class RxTest {
                 @Test
                 public void testBlockingLatest() {
                     Observable<Long> source =
                             Observable.interval(1, TimeUnit.MICROSECONDS)
                             .take(1000);
                     Iterable<Long> iterable = source.blockingLatest();
                     for (Long i: iterable) {
                         System.out.println(i);
                     } }
             }
The output is as follows:
            0
            49
            51
            53
            55
            56
            58
            ...
```
#### blockingMostRecent()
  - but it will re-consume the latest value repeatedly for every next() call from the iterator even if it was consumed already
  - It also requires a defaultValue argument so it has something to return if no value is emitted yet
```
             import io.reactivex.Observable;
             import org.junit.Test;
             import java.util.concurrent.TimeUnit;
             public class RxTest {
                 @Test
                 public void testBlockingMostRecent() {
                     Observable<Long> source =
                             Observable.interval(10, TimeUnit.MILLISECONDS)
                             .take(5);
                     Iterable<Long> iterable = source.blockingMostRecent(-1L);
                     for (Long i: iterable) {
                         System.out.println(i);
                     } 
                 }
             }
The output is as follows:
            -1
            -1
            -1
            ...
            0
            0
            0
            ...
            1
            1
            1
            ...
```
### TestObserver and TestSubscriber, TestScheduler
#### TestObserver
  - used for Observable, Single, Maybe, and Completable sources
  - TestObserver implements Observer, MaybeObserver, SingleObserver, and CompetableObserver to support all these reactive types
  - If you live test a long-running asynchronous source, you might want to use awaitCount() to wait for a minimum number of emissions to assert with and not wait for the onComplete() call
```
import io.reactivex.Observable;
             import io.reactivex.observers.TestObserver;
             import org.junit.Test;
             import java.util.concurrent.TimeUnit;
             public class RxTest {
                 @Test
                 public void usingTestObserver() {
                     //An Observable with 5 one-second emissions
                     Observable<Long> source = Observable.interval(1, TimeUnit.SECONDS)
                                                         .take(5);
                     //Declare TestObserver
                     TestObserver<Long> testObserver = new TestObserver<>();

                     //Assert no subscription has occurred yet
                     testObserver.assertNotSubscribed();

                     //Subscribe TestObserver to source
                     source.subscribe(testObserver);

                     //Assert TestObserver is subscribed
                     testObserver.assertSubscribed();

                     //Block and wait for Observable to terminate
                     testObserver.awaitTerminalEvent();

                     //Assert TestObserver called onComplete()
                     testObserver.assertComplete();

                     //Assert there were no errors
                     testObserver.assertNoErrors();

                     //Assert 5 values were received
                     testObserver.assertValueCount(5);

                     //Assert the received emissions were 0, 1, 2, 3, 4
                     testObserver.assertValues(0L, 1L, 2L, 3L, 4L);

                   }
               }
```
#### TestSubscriber
  - used for Flowable sources
#### TestScheduler
  - did you notice that testing a time-driven Observable or Flowable requires that time to elapse before the test completes?
  - If we have a lot of unit tests that deal with time-driven sources, it can take a long time for testing to complete
  - It is a Scheduler implementation that allows us to fast-forward by a specific amount of elapsed time
  - we can do any assertions after each fast-forward to see what events have occurred
  - it is not a thread-safe Scheduler and should not be used with actual concurrency
  - A common pitfall is complicated flows that use many operators and Schedulers are not easily configurable to use TestScheduler. In this case, you can use RxJavaPlugins.setComputationScheduler() and similar methods that override the standard Schedulers and inject TestScheduler in its place
```
             import io.reactivex.Observable;
             import io.reactivex.observers.TestObserver;
             import io.reactivex.schedulers.TestScheduler;
             import org.junit.Test;
             import java.util.concurrent.TimeUnit;
             public class RxTest {
                 @Test
                 public void usingTestScheduler() {
                     //Declare TestScheduler
                     TestScheduler testScheduler = new TestScheduler();

                     //Declare TestObserver
                     TestObserver<Long> testObserver = new TestObserver<>();

                     //Declare Observable emitting every 1 minute
                     Observable<Long> minuteTicker =
                             Observable.interval(1, TimeUnit.MINUTES, testScheduler);

                     //Subscribe to TestObserver
                     minuteTicker.subscribe(testObserver);

                     //Fast forward by 30 seconds
                     testScheduler.advanceTimeBy(30, TimeUnit.SECONDS);

                     //Assert no emissions have occurred yet
                     testObserver.assertValueCount(0);

                     //Fast forward to 70 seconds after subscription
                     testScheduler.advanceTimeTo(70, TimeUnit.SECONDS);

                     //Assert the first emission has occurred
                     testObserver.assertValueCount(1);

                     //Fast Forward to 90 minutes after subscription
                     testScheduler.advanceTimeTo(90, TimeUnit.MINUTES);

                     //Assert 90 emissions have occurred
                     testObserver.assertValueCount(90);
                 }
             }
```
### RxJava debugging strategies
  - There are efforts in creating effective debugging tools for RxJava, most notably the Frodo library for Android 
  - We will not cover any debugging tools for RxJava as nothing has been standardized quite yet
  - we will learn about an effective approach that you can take to debug reactive code
  - You can also research RxJava debugging libraries to get detailed logs without modifying your code
#### doOnNext(), doOnError(), doOnComplete(), doOnSubscribe()

## RxJava on Android
## Using RxJava for Kotlin New