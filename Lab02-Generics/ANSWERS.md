# Lab 02 - Answers

## In the lab

**Part 1.** Which line fails, and is it at compile time or at run time?

- My prediction:Line 12 fails at run time. get() returns Object, so the compiler accepts the cast to String, but the box holds an Integer.
- What happened:It compiled, printed "Name: Sara", then stopped at line 12 with a ClassCastException (Integer cannot be cast to String). After changing Box to Box<T>, Java reports the same mistake at compile time instead.

**Part 3.** What does the compiler say when `max` has no bound, and why?
The compiler says "The method compareTo(T) is undefined for the type T". Without a bound, T can be any type, so the compiler only knows it has the methods of Object, and Object has no compareTo. It is right because some types cannot be compared.

**Part 4.** Why does Java refuse to pass a `List<Integer>` to `sum(List<Number>)`?

- My prediction: No. Integer is a subclass of Number, but List<Integer> is not a subtype of List<Number>, so the call will not compile.
- After the experiment: Java refused the call. If it were allowed, sum could run numbers.add(3.14) and put a Double inside a List<Integer>, which would break the list. With List<? extends Number> the call works, but the compiler rejects add(3.14) because it does not know the exact type of the list.

## At home

**Q1.** Compiler message for the wrongly ordered pipeline, and what it means:
The compiler says "Cannot infer type argument(s) for <S> then(Transformer<? super R,? extends S>)". The first step, length, turns the String into an Integer, so R is now Integer. The next step calls trim, which Integer does not have, so the compiler cannot work out the output type S. The steps do not fit together, and Java reports it before the program runs.

**Q2.** Why does `then` need its own type parameter `S`? Why is `R` not enough? then adds a step that takes R, the current output, and returns a new type S. The result is a pipeline from the original input to S. With only R, every new step would have to return the same type as the step before it.

**Q3.** What would go wrong if `then` changed the current pipeline and returned `this`? The old pipeline would change too. For example, if base trims a string and I call base.then(s -> s.length()), base would now return an Integer, although its type still says Pipeline<String, String>. Any other pipeline built from base would also get the extra step.

**Q4.** The `List<Transformer<?, ?>>` design: where is a cast needed, and what is lost? A cast is needed when running the steps, because the compiler does not know that the output of one step matches the input of the next. We lose compile-time checking, so steps in the wrong order fail at run time with a ClassCastException.
