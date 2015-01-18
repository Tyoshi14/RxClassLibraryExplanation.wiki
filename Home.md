Welcome to the RxClassLibraryExplanation wiki!
本项目的目的是解释Rx.NET的设计思路和实现细节，为按照其范式编写扩展Rx.NET的功能提供支撑。

本项目的第一步是从[System.Reactive.Linq/Reactive/Linq](https://github.com/Tyoshi14/RxClassLibraryExplanation/tree/master/System.Reactive.Linq/Reactive/Linq)入手，首先解释以下文件所给出的public static partial class Observable中提供的扩展方法的调用结构和实现方法。

* [Observable.Aggregates.cs](https://github.com/Tyoshi14/RxClassLibraryExplanation/blob/master/System.Reactive.Linq/Reactive/Linq/Observable.Aggregates.cs)
* [Observable.Creation.cs](https://github.com/Tyoshi14/RxClassLibraryExplanation/blob/master/System.Reactive.Linq/Reactive/Linq/Observable.Creation.cs)
* [Observable.Multiple.cs](https://github.com/Tyoshi14/RxClassLibraryExplanation/blob/master/System.Reactive.Linq/Reactive/Linq/Observable.Multiple.cs)
* [Observable.Single.cs](https://github.com/Tyoshi14/RxClassLibraryExplanation/blob/master/System.Reactive.Linq/Reactive/Linq/Observable.Single.cs)
* [Observable.Blocking.cs](https://github.com/Tyoshi14/RxClassLibraryExplanation/blob/master/System.Reactive.Linq/Reactive/Linq/Observable.Blocking.cs)
* [Observable.StandardSequenceOperators.cs](https://github.com/Tyoshi14/RxClassLibraryExplanation/blob/master/System.Reactive.Linq/Reactive/Linq/Observable.StandardSequenceOperators.cs)
* [Observable.Time.cs](https://github.com/Tyoshi14/RxClassLibraryExplanation/blob/master/System.Reactive.Linq/Reactive/Linq/Observable.Time.cs)

# public static partial class Observable 核心方法的设计思路和实现架构
请完善此部分。所谓核心方法，就是上面提到的文件中所包括的那些
```
public static TResult MethodName<...>(this IObservable<TSource> source, ...)
```
