# Chapter 1:
### Binding Times 
1) Language Definition Time Binding:
	- Arbitrarily decided at language design.
	- Decides meaning (semantics)
2) Language Implementation Time:
	- Decides mechanism -- how to implement meaning in hardware.
	- Deferred sometimes, as platforms vary.
	- Some languages will make guarantees to avoid ambiguity -> sometimes a part of the language definition time binding.
3) Compile Time Binding:
	- Compiler binds an variable to its relevant type/data structure.
	- Checks to see if use of variable is valid, given type/data structure.
4) Link Time:
	- An identifier gets bound to implementation code in another module/library (think declaring a function in a C++ header file, and the linker connecting calls to it with the compiled implementation file).
5) Load Time: 
	- Loading the contents of the program into memory.
	- Identifiers (e.g., global/static variables, code) are bound to their actual memory addresses.
6) Run Time:
	- Identifiers are bound to specific values.
	- Most flexible binding--things decided when the program runs.

### Programming Paradigms/Styles:
1) Imperative:
	- von Neumann architecture:  
		- uniform representation of instructions and data in main memory.
	- Fetch-Decode-Execute cycle:
		1) Fetch: CPU retrieves the next instruction from memory (using program counter).
		2) Decode: CPU determines what the machine instruction means (its opcode and operands).
		3) Execute: performs instructions from decoding step.
		4) go back to step 1
	- Use of assignment to modify the values of variables (abstractions of memory cells).
2) Functional :
	- Function-based programming.
	- Functions are first-class entities.
	- Programmer describes computation by calling series of function that cascade set of return values to each other.
	- Typically doesn't involve variables and assignment.
	- Side effects are usually absent from functional programming.
	- Recursion is a primary means of repetition.
	- Goal:
		- To bring programming closer to mathematics.
3) Object-Oriented :
	- Develops a solution to a problem as a collection of objects communicating by passing messages to each other.
	- Unifies concepts of data + procedural abstraction through the constructs of classes and objects.
	- Functional programming's closures can simulate objects (a closure bundles data with the procedures that act on it), so they are a conceptual precursor to OOP.
4) Logic/Declarative :
	- Programming that describes *what* is to be computed not *how*
	- Referred to as rule-based
	- Usually becomes less efficient as layers of abstraction takes away the ability to fine-tune program's finer details.
5) Bottom-up :
	- Solving a family of problems, by building a language around that family of problems
6) Synthesis :
	- Describes the combination of programming language paradigms/styles. (styles like functional working well with bottom-up)
7) Language Evaluation: 
	- Common criteria for judging a language: readability, writability, reliability, and cost.
8) Thought Process For Problem Solving:
	- Pick the paradigm/style (or combination of them) that best fits the problem, rather than forcing every problem into one style.

# Chapter 2: Formal Languages & Grammars:
## Formal Languages:
### Kleene Closure
- For a set of strings (or alphabet) $A$, $A^*$ is the set of all strings formed by concatenating zero or more strings from $A$ (pieces may differ, and the empty string $\epsilon$ is always included).
- Ex:$$meatmeatmeat \in (meat)^*\text{, i.e. "meatmeatmeat" is one of the elements of } (meat)^*$$
- $\Sigma^*$ = every string that can be built from alphabet $\Sigma$.
### What Is A Formal Language?
- A set of strings
- $\text{Formal language }L \subseteq \Sigma^* \text{, where each string from } \Sigma^* \text{ in } L \text{ is called a sentence}$
### Finite Language
- Formal language with finite number of sentences.

## Regular Expressions & Regular Languages:
- Regular expressions have their own alphabet + syntax, not to be confused with the alphabet and syntax of a regular language.
- A regular expression denotes (describes) a formal language: a regular language.
### Operators Of Regex:
- \* : Kleene closure operator; for regex $r$, $r^*$ is zero or more concatenations of r to itself.
- $\emptyset$ : the empty set (denotes the language with no strings).
- $\epsilon$ : the empty string (denotes the language $\{\epsilon\}$).
- Concatenation: written by juxtaposition, $rs$ = a string from $r$ followed by a string from $s$.
- Union/alternation: $r \mid s$ (many texts write $r + s$) = a string from $r$ **or** from $s$.
	- ⚠️ Check which symbol the textbook uses for union; in practical regex (grep, Java), `+` means "one or more" ($r^+ = rr^*$).
- ( : delimiter for indicating opening of an expression
- ) : delimiter for indicating closing of an expression.
- Precedence (highest → lowest): $*$, concatenation, union.

### Finite-State Automata: 
- A mechanism that can determine if a string is a sentence in a target (regular) language.
- Reads the string one symbol at a time, moving between states; accepts if it ends in an accepting state.
## Grammars & Backus-Naur Form:
### Formal Definition Of A Grammar:
- $G = ({V,\Sigma,P,S})$, where:
1) $V$ - non-terminal alphabet
2) $\Sigma$ - terminal alphabet
3) $P$ - finite set of production rules, each in the form of $x \rightarrow y$, where $x \text{ and } y$ are strings over $\Sigma \cup V$ and $x \neq \epsilon$ (the left side is non-empty and contains at least one non-terminal)
4) $S$ - the start symbol, $S \in V$ 

- Productions are impossible without non-terminal alphabet symbols.
- The language of $G$, $L(G)$, is the set of all terminal-only strings derivable from $S$.
#### Example:
$$\begin{align}S \rightarrow bT \\ T \rightarrow acT \\ T \rightarrow \epsilon \end{align}$$, where:
$V = \{S,T\}$
$\Sigma = \{ a, b, c\}$
$P = \text{the diagram above}$
$S = S$
$L(G) = b(ac)^* = \{b, bac, bacac, ...\}$
#### Regular Grammar By Chomsky Hierarchy:
-  A regular grammar is either (where $X, Y \in V$ and $z \in \Sigma^*$):
	- a right-linear grammar: $$\begin{align} X \rightarrow zY \\ X \rightarrow z \end{align}$$
	- or a left-linear grammar:$$\begin{align} X \rightarrow Yz \\ X \rightarrow z \end{align}$$
- right-linear grammar or left-linear grammar $\leftrightarrow$ regular grammar
	- ⚠️ Not just any "linear" grammar: $S \rightarrow aSb \mid \epsilon$ is linear (one non-terminal on the right) but generates $a^nb^n$, which is **not** regular.
	- Mixing right-linear and left-linear rules in one grammar can also produce a non-regular language.
- Define a class of languages known as regular languages.

##### Properties Defining Regular Languages:
1) Denoted by regular expressions
2) Generated by regular grammars
3) Recognized by finite state automata


## Context-Free Languages & Grammars:
#### Example:
$A \rightarrow aAbBc$
$A \rightarrow db$
$B \rightarrow hBh$
$B \rightarrow \epsilon$

- Every production has a single non-terminal on the left side; the right side can be any string over $\Sigma \cup V$.
- Unlike regular grammars, they don't have to be left-linear or right-linear (non-terminals can appear anywhere on the right side, as in $A \rightarrow aAbBc$).
- More powerful than regular grammars: can describe nesting/matching, e.g. balanced parentheses or $a^nb^n$.
- Recognized by pushdown automata (FSA + a stack).
- **EBNF** (extended BNF) notation: items enclosed in brackets `[ ]` are optional; items in braces `{ }` repeat zero or more times.

**Shift-Reduce Parsing Algorithm:**
![[Pasted image 20260914120816.png]]
### Ambiguity
**Shift reduce conflict:**
- At some step the parser can't decide whether to **shift** the next token onto the stack or **reduce** what's already on the stack by a production.
	- Ex: in `1 - 2 - 3`, after seeing `1 - 2`, should it reduce now (left-associative) or shift `- 3` first (right-associative)?
- Usually resolved by a convention of precedence/associativity (or the default "prefer shift").

**Reduce-reduce conflict:**
- At some step the top of the stack matches the right side of **two or more different productions**, and the parser can't decide which one to reduce by.

**Parse Trees:**
- The most common source of shift-reduce and reduce-reduce conflicts is an ambiguous grammar (though an unambiguous grammar can still cause conflicts for a particular parser type).
- A grammar is **ambiguous** if some sentence has more than one parse tree.
- Parse of a sentence can be graphically represented.
- Root of the tree = start symbol.

**Syntactic Ambiguity:**

| Concept             | Syntactic Structure(s) | Meaning  | Example                            |
| ------------------- | ---------------------- | -------- | ---------------------------------- |
| Syntactic Ambiguity | multiple               | multiple | They are moving pictures           |
| Semantic Ambiguity  | one                    | multiple | The mouse was right on my computer |
**Grammar Disambiguation Methods:**
- Either make custom rules for a language, that address precedence + associativity.
- Revise grammar to disambiguate it.
	- Some grammars can modify productions to remove ambiguity caused by precedence (e.g., one non-terminal per precedence level: expr → term → factor).
	- Left-recursive rules ($E \rightarrow E - T$) give left associativity; right-recursive rules give right associativity.

# Chapter 3:
## Scanning and Parsing
- Required by all language implementations (compilers and interpreters) before the program can be translated or run.
- Scanning $\leftrightarrow$ Lexical Analysis
- Parsing $\leftrightarrow$ Syntactic Analysis

**Data Flow:**
 Source program (string of characters) $\rightarrow$ (regular grammar) scanner $\rightarrow$ list of tokens $\rightarrow$ (context free grammar) parser $\rightarrow$ parse tree / abstract-syntax tree.
- **Lexeme:** the actual characters of a unit in the source (e.g. `count`, `42`).
- **Token:** the category of a lexeme (e.g. identifier, integer literal).

# Chapter 4:
- How programming languages behave from the human perspective???
## Compiled:
- A compiler translates the whole source program into a target language (usually machine code) **before** it runs; the output is then executed directly by the hardware.
- Usually faster to run; errors in syntax/types are found at compile time.
### Example(s) Of Compiled Language(s):
- C, C++.
## Hybrid:
- Some languages use a hybrid of compiler + interpreter.
- Takes a source language -> translates (compiles) it to an intermediate form (bytecode) -> runs the bytecode on a VM that interprets it (often with a JIT compiler).
### Example(s) Of Hybrid Language(s):
- Java (javac → bytecode → JVM).
- Python (CPython compiles to `.pyc` bytecode, then interprets it).
## Interpreted:
- Take source code and run it directly, without producing a separate executable. (An interpreter may translate to a lower-level form internally as it goes)
### Example(s) Of Interpreted Language(s):
- Shell scripts, early BASIC; Scheme in a REPL. (Python is usually *called* interpreted, but its main implementation is really hybrid.)
# Chapter 5: Functional Programming In Scheme
- All Scheme notes are in the dedicated [[#Scheme]] section.

# Chapter 6: Binding & Scope
## Scope:
- Nesting `let` expressions $\rightarrow$ creates nested scopes.
### Lexical Scope
- Variable's meaning is determined by where it is written in the source code. 
- Lexical Scope:
``` scheme
(define b 10)
(define (show) b)
(define (call-show b) (show))
(call-show 20) ; 10
```
- Scheme, ML, and Haskell use lexical scope.

### Dynamic Scope
- Variable's meaning is determined by the active function call.
- Dynamic Scope:
``` scheme
(define b 10)
(define (show) b)
(define (call-show b) (show))
(call-show 20) ; 20 (hypothetical: real Scheme gives 10)
```
- Uses the most recent binding of `b` on the call stack (the one made by `call-show`).
- Used by early Lisps, Bash, Perl's `local`.

- How bindings and scope work mechanically (closures, `set!`, the environment model): see [[#Mutation & Closures]] and [[#Environment Model]] in the Scheme section.

# Chapter 7: Type Systems
- ML and Haskell are both **statically typed with type inference**: types are checked at compile time like C/Java, but you rarely write them (think `auto` everywhere). Details: [[#ML]], [[#Haskell]].

| Term                | Meaning                                                                           | Examples         |
| ------------------- | --------------------------------------------------------------------------------- | ---------------- |
| Static Type System  | Types are checked and almost all type errors are detected before run-time.        | ML, Haskell, Java, C |
| Dynamic Type System | Types are checked and most type errors are detected at run-time.                  | Scheme, Python   |
| Safe Type System    | Does not permit the integrity constraints of types to be deliberately violated.   | ML, Haskell, Java |
| Unsafe Type System  | Permits the integrity constraints of types to be deliberately violated.           | C, C++ (casts, pointer arithmetic) |
| Explicit Typing     | Requires the type of each variable to be explicitly declared.                     | C, Java          |
| Implicit Typing     | Does not require the type of each variable to be explicitly declared.             | ML, Haskell (type inference), Scheme |
### Parametric Polymorphism:
- The ability to write code that works the same way for any type by using a type param in place of a specific type.
- Java generics: `<T> T identity(T x) { return x; }`
- ML: type variables like `'a` (see [[#ML]]). Haskell example: [[#Parametric Polymorphism (Haskell)]].

## Scheme-Style Lists In Java
Scheme-style list in Java (Functional):
``` java
void main(){
	// same as (cons 1 (cons 2 (cons 3 '())))
	IntList list = from(1, from(2, from(3, emptyList)));
}

sealed interface IntList permits EmptyIntList, NonemptyIntList {}
record EmptyIntList() implements IntList {}
record NonemptyIntList(int first, IntList rest) implements IntList {}

// like '()
IntList emptyList = new EmptyIntList();

// like cons
IntList from(int first, IntList rest){
	return new NonemptyIntList(first, rest);
}

// like car
int first(IntList list){
	return switch(list){
		case EmptyIntList _ -> throw new RuntimeException();
		case NonemptyIntList neil -> neil.first();
	};
}

// like car, alternative: pattern matching with record deconstruction
int first2(IntList list){
	return switch(list){
		case EmptyIntList _ -> throw new RuntimeException();
		case NonemptyIntList(int first, var _) -> first;
	};
}

// like cdr
IntList rest(IntList list){
	return switch(list){
		case EmptyIntList _ -> throw new RuntimeException();
		case NonemptyIntList(var _, IntList rest) -> rest;
	};
}
```
- No `default` case needed: the interface is `sealed`, so the compiler knows these are the only two cases.
- `_` (unnamed pattern) needs Java 22+; `void main()` without a class needs Java 25.

Scheme-style list in Java (OO):
``` java
void main() {
	IntList list = IntList.from(1, IntList.from(2, IntList.from(3, IntList.empty())));
	System.out.println(list.sum()); // 6
}

sealed interface IntList permits EmptyIntList, NonemptyIntList {
	int first();
	IntList rest();
	int sum();

	static IntList empty(){
		return EmptyIntList.INSTANCE;
	}

	static IntList from(int first, IntList rest){
		return new NonemptyIntList(first, rest);
	}
}

record EmptyIntList() implements IntList{
	static final EmptyIntList INSTANCE = new EmptyIntList();

	@Override
	public int first(){
		throw new RuntimeException();
	}
	
	@Override 
	public IntList rest(){
		throw new RuntimeException();
	}
	
	@Override
	public int sum(){
		return 0;
	}
}

record NonemptyIntList(int first, IntList rest) implements IntList{
	// don't have to write methods first() and rest(): a record automatically generates an accessor method for each component, and those satisfy the interface.
	@Override
	public int sum(){
		return first + rest.sum();
	}
}
```

# Chapter 8: Currying & Higher-Order Functions
## Lambdas In Java
In Java, a lambda expression's target type must be a **functional interface** (an interface with exactly one abstract method); the lambda becomes an instance of that interface.
```java
Predicate<Integer> isEven = x -> x % 2 == 0;
isEven.test(4); // true
```

Conventions for naming the single method (see table below):
- Predicate: test
- Consumers: accept
- Functions: apply
- Suppliers: get

| Interface | Takes | Returns | Method |
|---|---|---|---|
| `Function<T, R>` | T | R | `apply` |
| `BiFunction<T, U, R>` | T, U | R | `apply` |
| `Consumer<T>` | T | nothing | `accept` |
| `BiConsumer<T, U>` | T, U | nothing | `accept` |
| `Supplier<T>` | nothing | T | `get` |
| `Predicate<T>` | T | boolean | `test` |
| `BiPredicate<T, U>` | T, U | boolean | `test` |
| `UnaryOperator<T>` | T | T | `apply` |
| `BinaryOperator<T>` | T, T | T | `apply` |
| `Runnable` | nothing | nothing | `run` |

## Partial Function Application:
- Reducing the params of a function (Like some params are prefilled 🥀)
- Takes a function f of n parameters as well as arguments a1, ..., am for the first m parameters, and returns a function g of n - m parameters such that g(a_m+1, ..., an) = f(a1, ..., am, a_m+1, ..., an).
- Examples: [[#Partial Application, Currying & Uncurrying]] (Scheme), [[#Currying & Partial Application]] (Haskell).

## Currying:
- **Currying:** turning a function of n parameters into a chain of n functions of one parameter each.
	- ((A, B) -> C) -> (A -> (B -> C))
- Partial application vs currying: partial application *fixes* some arguments; currying *restructures* the function so that partial application is just calling it with fewer arguments.
### Uncurrying:
- (A -> (B -> C)) -> ((A, B) -> C)

## Fold L & R
- **fold-left:** reduce a list from left to right: `(((init f x1) f x2) f x3)`.
- **fold-right:** reduce a list from right to left: `(x1 f (x2 f (x3 f init)))`.
- Examples: [[#Folds]] (Scheme).

## Evaluation Order
### Applicative Order (Eager) Evaluation:
- Most programming languages use this (Scheme, ML, C, Java).
- Arguments are evaluated at the time that they are passed to a procedure/function.
### Normal Order (Lazy) Evaluation:
- Arguments are evaluated only when (and if) their values are needed.
- Evaluating each argument at most once, and only when needed = **call-by-need** (what Haskell does). Using plain thunks (re-evaluated every call) = **call-by-name**.
- Mimicking it in Scheme: [[#Delayed Evaluation]]. Haskell: [[#Lazy Evaluation]].

# Scheme
## Overview
- Functional, dynamically typed dialect of Lisp.
- Fully parenthesized **prefix** notation (S-expressions); code and data are both lists.
- Run in a **REPL** (Read → Eval → Print → Loop). File extension: `.scm`
- Uses applicative order (eager) evaluation and lexical scope.

## Hello World
```scheme
(display "Hello, World!")
(newline)
```

## Basics
- Comments: `;` (to end of line)
- Literals evaluate to themselves: `42 ; 42`, `"hi" ; "hi"`
- Types: numbers (`42`, `3.14`, `1/3`), booleans (`#t`, `#f`), strings, symbols (`'a`), empty list (`'()`)
- **Only `#f` is false**; `0` and `'()` are true.
	- Every value other than `#f` is **treated as true** in a test (but isn't equal to `#t`: `(eq? 1 #t) ; #f`).

## `define` & Identifiers
```scheme
(define pi 3.1415)
pi   ; 3.1415
```
- Identifiers may contain `- ? ! * < > =` etc.
- **Forbidden** in identifiers: whitespace, `( ) [ ] { }`, `" , ' ` ;` `|` `\`, and a leading `#`
	- Can't look like a number: `123`, `+5`, `-2.5` are numbers, not names (but `+`, `-`, `...` are valid names; `1+` works in Racket/Guile but not in standard R7RS)
	- A lone `.` is reserved (used in dotted pairs)
- Conventions: `?` = predicate (`null?`), `!` = mutation (`set!`), `->` = conversion (`string->number`)

## Procedures
- Procedures = Java's functions. Call: `(<procedure-name> <args...>)`
- **Evaluation rule:** evaluate the operator and all arguments, then apply.
- Operators are procedures with values: `+ ; #<procedure:+>`
- Not necessarily binary: `(+ 1 2 3) ; 6`
- Infix → prefix: `(1 + 2 + 3) * (4 - 5) + 6` → `(+ (* (+ 1 2 3) (- 4 5)) 6) ; 0`
- Every `(` is a call: `((+ 1 2))` is an error (3 is not a procedure).

## Conditionals
```scheme
(if <test> <then> <else>)
(if (> 3 2) 'yes 'no)   ; yes

(cond (<test1> <expr1>)
      (<test2> <expr2>)
      (else <default>))
```
- `cond` checks tests top to bottom and returns the first match.
- Don't wrap a non-call test in parentheses: `(if (x) ...)` calls `x`.
- Common tests: `= < >`, `null?`, `pair?`, `zero?`, `even?`, `equal?`, `and`, `or`, `not`

### `and` & `or` (Kinks Of Scheme)
```scheme
(and 1 2 3)    ; 3
(or 1 2 3)     ; 1
(and 1 #f 3)   ; #f
(or 5 #f 3)    ; 5
(or 5 (/ 5 0)) ; 5
(and #f (/ 5 0)); #f
```
- `and` returns the first false value or else the last value; `or` returns the first true value or else `#f`.
- `and`/`or` are special forms that **short-circuit**: they stop evaluating as soon as the answer is known, which is why `(/ 5 0)` never runs above.

## Quote & Symbols
- `(quote a) ; a` returns the **symbol** `a`, unevaluated. Sugar: `'a`
- `(+ 1 'a)` is an error.
- `'(1 2 3)` is list data; `(1 2 3)` is an error (1 is not a procedure).

## Special Forms
- `define`, `lambda`, `if`, `cond`, `quote`, `let`, `and`, `or`, `delay`
- **Rule:** their arguments are **not** all evaluated before running. Each form decides what to evaluate.
	- `define` doesn't evaluate the name; `lambda` doesn't evaluate the body until called; `quote` never evaluates.
	- `(if #t 1 (/ 1 0)) ; 1`, since the else branch is never evaluated.

## `lambda`
- `(lambda (<params>) <body>)` creates an anonymous procedure.
```scheme
((lambda (x) (+ x 1)) 5)                ; 6
(define successor (lambda (x) (+ x 1))) ; give it a name
(define (successor x) (+ x 1))          ; shorthand, same thing
(successor 5)                           ; 6
```
- Procedures are **first-class**: they can be stored, passed and returned.

## `let`, `let*`, `letrec`:
- **Let**
	- Declares scope-local variables
``` scheme
(let ((x 2) (y 3)) (* x y)) ; 6

(let ((a 1) (b 2) (c 3))
	(+ a (* b c))) ; 7
	
a ; error
```
- `let*`
	- Allows later bindings to depend on earlier ones
	- Binding done at runtime in sequence from left to right.
- `letrec`
	- Allows bindings to depend on themselves
	- Allows earlier bindings to depend on later ones (inside `lambda` bodies, since those run later)
	- Useful for recursive and mutually recursive procedures
``` scheme
(let ((x 2) (y (* x 3))) y)    ; error: x not visible to y's init in let
(let* ((x 2) (y (* x 3))) y)   ; 6

(letrec ((even? (lambda (n) (if (zero? n) #t (odd? (- n 1)))))
         (odd?  (lambda (n) (if (zero? n) #f (even? (- n 1))))))
  (even? 10))                  ; #t
```
- `let` is syntactic sugar for applying a `lambda`: `(let ((x 1)) body)` = `((lambda (x) body) 1)`
- Nesting `let` expressions creates nested scopes (see [[#Lexical Scope]]).

## Pairs
| Operation   | Procedure    | Meaning                                       |
| ----------- | ------------ | --------------------------------------------- |
| Create Pair | `(cons x y)` | constructs a pair of `x` and `y`              |
| Get First   | `(car p)`    | left value ("Contents of the Address part of Register", from the IBM 704)   |
| Get Second  | `(cdr p)`    | right value ("Contents of the Decrement part of Register") |

```scheme
(define p (cons 10 20))   ; same as '(10 . 20)
p         ; (10 . 20)
(car p)   ; 10
(cdr p)   ; 20
```

## Lists
- A list is `'()` or a pair whose `cdr` is a list.
```scheme
(cons 1 2)              ; (1 . 2), a pair (not a proper list)
(cons 1 (cons 2 '()))   ; (1 2), a proper list
```
- On a list, `car` = first element, `cdr` = rest. `(cadr L)` = `(car (cdr L))`

| Procedure            | Example                                      |
| -------------------- | -------------------------------------------- |
| `(list a b ...)`     | `(list '(1 3) '(2) '()) ; ((1 3) (2) ())`    |
| `(length L)`         | `(length '(1 (2 3) 4)) ; 3`                  |
| `(append L1 L2 ...)` | `(append '(1 2) '(3)) ; (1 2 3)`             |
| `(reverse L)`        | `(reverse '(1 2 3)) ; (3 2 1)`               |
| `(null? L)`          | `(null? '()) ; #t`                           |

> [!tip] `cons` vs `list` vs `append`
> ```scheme
> (cons   '(1 2) '(3 4))   ; ((1 2) 3 4)
> (list   '(1 2) '(3 4))   ; ((1 2) (3 4))
> (append '(1 2) '(3 4))   ; (1 2 3 4)
> ```

## Recursion on Lists
- Pattern: **base case** `(null? L)`, then **recursive case**: use `(car L)`, recurse on `(cdr L)`.
```scheme
(define (sum L)
  (if (null? L)
      0
      (+ (car L) (sum (cdr L)))))
(sum '(1 2 3))   ; (+ 1 (+ 2 (+ 3 0))) = 6
```

## Many Arg Procedure:
``` scheme
; the dot collects all arguments into one list: args
(define (add-many . args)
	(if (null? args)
		0
		(+ (car args) (apply add-many (cdr args)))))
(add-many 1 2 3) ; 6
```
- `apply` is needed in the recursive call: `(add-many (cdr args))` would pass the rest as **one** list argument, not as separate arguments.
- `(lambda args ...)` (no parentheses around `args`) does the same for an anonymous procedure.

## Higher-Order Procedures
- Take a procedure as input and/or return one.
- `(map <procedure> L)` applies the procedure to each element: `(map successor '(1 2 3)) ; (2 3 4)`
- `(apply + '(1 2 3)) ; 6`
- `(filter even? '(1 2 3 4)) ; (2 4)` (Racket / SRFI-1)
```scheme
(define (my-map f L)
  (if (null? L)
      '()
      (cons (f (car L)) (my-map f (cdr L)))))

(define (make-adder n)       ; returns a procedure (a closure)
  (lambda (x) (+ x n)))
((make-adder 5) 10)          ; 15
```
### Predicates:
- Tests a value for an answer and returns a Boolean if it passes the test:
- **Types Of Predicates:**
	- `null?`
	- `even?`
	- Procedure name usually ends with `?`.

#### Example(s):
``` scheme
(define (filter predicate L)
	(cond
	((null? L) '())
	((predicate (car L)) (cons (car L) (filter predicate (cdr L))))
	(else (filter predicate (cdr L)))))

; type: (A, B -> B), B, List<A> -> B   (often A = B, e.g. (reduce + 0 '(1 2 3)) ; 6)
(define (reduce f init L)
	(if (null? L)
	init
	(f (car L) (reduce f init (cdr L)))))
```

## Folds
```scheme
; reduce from left to right
(define fold-left
	(lambda (lst init f)
		(if (null? lst)
			init
			(fold-left (cdr lst) (f init (car lst)) f))))
			
; reduce from right to left
(define fold-right
	(lambda (lst init f)
		(if (null? lst)
			init
			(f (car lst) (fold-right (cdr lst) init f)))))
(define sub (lambda (x y) (- x y)))
(fold-left '(1 2 3) 0 sub)  ; (((0 - 1) - 2) - 3) = -6

(fold-right '(1 2 3) 0 sub) ; (1 - (2 - (3 - 0))) = 2
```
- `fold-left` is tail recursive (the recursive call is the last thing done); `fold-right` is not.
- With a non-associative `f` (like subtraction), the two give different answers; with `+` they match.

## Partial Application, Currying & Uncurrying
``` scheme
; partial application: (papply f a1 ... am) returns a function of the remaining parameters
(define papply
	(lambda (f . first-args)
		(lambda rest-of-args
			(apply f (append first-args rest-of-args)))))
			
(define mult4 (lambda (a b c d) (* a b c d)))
(define foo (papply mult4 1 2))
(foo 3 4) ; 24
```
```scheme
; takes a function f of two parameters and returns a function of one parameter x, which returns a function of one parameter y, such that ((curry f) x) y = f(x, y)
(define curry
	(lambda (f)
		(lambda (x)
			(lambda (y) (f x y)))))
(((curry +) 1) 2) ; 3
```
```scheme
; takes a function f of a single parameter that returns a function g of a single parameter, and returns a function h of two parameters such that h(x, y) = f(x) (y)
(define uncurry
	(lambda (f)
		(lambda (x y) ((f x) y))))
((uncurry (curry +)) 1 2) ; 3
```

## Mutation & Closures
### Using `set!`
``` scheme
(define make-counter
	(lambda (n)
		(lambda () (set! n (+ n 1))
			n)))
(define c (make-counter 0))
(c) ; 1
(c) ; 2  -- n lives on in the closure's environment between calls
```

## Environment Model
- New model of evaluation needed once closures can be mutated with `set!`.
- **Binding:**
	- A pairing of a name and a value.
- **Environment:**
	- Sequence of frames.
	- **Frame:**
		- Contains variables
		- Can be shared between environments.
	- **Current Environment:**
		- Changes when the application runs a procedure.
	- **Global Environment:**
		- Top environment
		- Doesn't have an **enclosing environment**
	- **Enclosing Environment:**
		- for a frame _F_, the environment that _F_ points to. It’s the sequence of frames searched for a variable’s binding when _F_ has no binding for that variable. When _F_ is created by applying a procedure, its enclosing environment is the environment in which that procedure was created.
- **Combination:**
	- Procedure application
	- Example: Each of p, x1, x2, etc. Are evaluated, and the result of p is applied to the results of x1, x2, etc.
- **Rules** (precise, mechanical description of what a procedure does):
	- name-rule
		- A name _X_ evaluated in environment _E_ gives: value of _X_ in the first frame of _E_ where _X_ is bound. 
	- define-rule
		- A define special form evaluated in environment _E_. Creates or replaces a binding in the first frame of _E_.
	- set!-rule
		- A set! of variable _X_ in environment _E_
		- Changes the binding of _X_ in the first frame of _E_ where _X_ is bound (error if _X_ is unbound).
	- lambda-rule
		- Special form evaluated in environment _E_.
		- Creates a procedure whose environment pointer is _E_.
	- application-rule
		- Applying a procedure to arguments creates a **new frame** binding the procedure's parameters to the argument values.
		- The new frame's enclosing environment is the **procedure's** environment (where it was created), not the caller's (this is what makes scope lexical).
		- The procedure body is then evaluated in this new environment.
	- let (special form)
		- Evaluates the binding expressions in the current environment, then creates a new frame binding the names to those values (enclosing environment = current environment), and evaluates the body there.
		- Same as applying a `lambda`: `(let ((x 1)) body)` = `((lambda (x) body) 1)`.

## Delayed Evaluation
### Mimicking Lazy Evaluation (Normal Order):
```scheme
(define (foo x y)
	(if (zero? x) x (y)))

(foo (* 3 0) (lambda () (/ 3 0))) ; 0 -- the thunk is never called, so no division by zero
```
**Thunk/Delayed Expression/Promise:**
- A procedure of zero parameters that when called evaluates an expression.
- Wrapping an argument in a thunk delays its evaluation until (and unless) the thunk is called.

**`delay` & `force`:**
- `delay` (special form) - doesn't evaluate its expression; returns a **promise** (a thunk that remembers its result).
- `force` (an ordinary procedure) - evaluates a promise's expression and returns the value.
```scheme
(define p (delay (begin (display "computing ") (* 6 7))))
(force p) ; prints "computing ", returns 42
(force p) ; 42 -- no print; the saved value is reused
```
- Delay and Force implement "memoization"; once the promise/delayed expression is evaluated for the first time, the result is saved (call-by-need).

- `my-delay` & `myforce`:
```scheme
(define-syntax my-delay (
	syntax-rules ()
		((my-delay exp) (lambda () exp))))
		
(define-syntax my-force (
	syntax-rules ()
	((my-force delayed-exp) (delayed-exp))))
```
- The native scheme version of delay uses memoization.

- `my-delay` & `my-force` memoized
```scheme
(define-syntax my-delay-memo (
	syntax-rules ()
		((my-delay-memo exp)
			(let
				((evaluated? #f) (value #f))
					(lambda () 
						(if evaluated?)
							value
							(let ((result exp))
								(set! value result)
								(set! evaluated #t)
								value))
								)))))
		
(define-syntax my-force-memo (
	syntax-rules ()
	((my-force-memo delayed-exp) (delayed-exp))))
```
## Streams:
- Lazy-evaluated lists.
- Save time/space by determining the next value only when needed.
```scheme
;; like the built in cons, but the second elt is undefined until needed.
(define-syntax stream-cons
	(syntax-rules (
		((stream-cons a b) (cons a (delay b)))))

;; returns the first value of the stream
(define (stream-car stream)
	(car stream))

;; evaluates the latter elt of the stream and returns it.
(define (stream-cdr stream)
	(force (cdr stream)))
	
;; returns a lazily evaluated list of integers from low to high.
(define (stream-range low high)
	(if (> low high)
	'()
	(stream-cons low (stream-range (+ low 1) high))))
	
(define (stream-ref stream i)
	(if (zero? i) 
		(stream-car stream)
		(stream-ref (stream-cdr stream) (- i 1))))
```
# ML
## Overview
- Functional and **statically typed with type inference**.
- Everything is an **expression**: `if` returns a value, like C's `?:`.
- **Eager** evaluation (like C); allows mutation through `ref`.
- Dialects: SML, OCaml, F#.

## Syntax
| Concept         | C / Java             | ML                       |
| --------------- | -------------------- | ------------------------ |
| Comment         | `//`, `/* */`        | `(* *)`                  |
| Not equal       | `!=`                 | `<>`                     |
| Negative number | `-5`                 | `~5`                     |
| Int division    | `7 / 2`              | `7 div 2`                |
| Float division  | `7.0 / 2`            | `7.0 / 2.0`              |
| Modulo          | `%`                  | `mod`                    |
| And / Or / Not  | `&&` `\|\|` `!`      | `andalso` `orelse` `not` |
| String concat   | `+` (Java)           | `^`                      |
| Cons (prepend)  | —                    | `1 :: [2,3]`             |
| Append lists    | —                    | `[1] @ [2]`              |
| Conditional     | `c ? a : b`          | `if c then a else b`     |
| Lambda          | `x -> x + 1` (Java)  | `fn x => x + 1`          |
| Define function | `int f(int x) {...}` | `fun f x = x + 1`        |
| Call function   | `f(1, 2)`            | `f(1, 2)` (tuple)        |

- `else` is always required, and both branches must have the same type.

## Types
- `int`, `real` (double), `bool`, `char` (`#"a"`), `string`, `unit` (≈ `void`, value `()`)
- **No implicit int ↔ real conversion** (unlike C): `1 + 2.0` is a type error.
	- `real(3)` → `3.0`; `floor`, `round`, `trunc` go real → int.
- `=` doesn't work on `real`; use `Real.==(x, y)`.
- **Tuple:** fixed size, mixed types: `(1, "a") : int * string`; `#1 (1, "a")` → `1`
- **List:** same type: `[1, 2, 3] : int list`; `hd`, `tl`, `null` = Scheme's `car`, `cdr`, `null?`
- `'a` is a type variable, like a Java generic `<T>` (parametric polymorphism).

## Bindings & Functions
```sml
val x = 5;                      (* val x = 5 : int  (immutable, like const) *)
fun f(x) = x + 1;               (* int -> int *)
f 10;                           (* 11 ; parens optional for one arg *)
fun add(x, y) = x + y;          (* int * int -> int ; one tuple argument *)
(fn x => x * 2) 5;              (* 10 *)

let val a = 1 val b = 2 in a + b end;   (* local vars: 3 *)
```

## Pattern Matching & Recursion
```sml
fun length([]) = 0              (* pattern matching instead of if/switch *)
  | length(x :: xs) = 1 + length(xs);   (* 'a list -> int *)
```

## Built-ins
- `explode` (string → char list), `implode` (char list → string), `size`, `map`, `foldl`, `foldr`

# Haskell
## Overview
- Functional and **statically typed with type inference**.
- Everything is an **expression**: `if` returns a value, like C's `?:`.
- **Lazy** (evaluates only when needed) and **pure** (side effects only inside `IO`).
- REPL: `ghci`.

## Hello World
```haskell
main = do
	putStrLn "Hello, world!"  -- print would show the quotes: "Hello, world!"
```

## Syntax
| Concept         | C / Java             | Haskell                     |
| --------------- | -------------------- | --------------------------- |
| Comment         | `//`, `/* */`        | `--`, `{- -}`               |
| Not equal       | `!=`                 | `/=`                        |
| Negative number | `-5`                 | `-5`, as arg `(-5)`         |
| Int division    | `7 / 2`              | ``div 7 2`` / ``7 `div` 2`` |
| Float division  | `7.0 / 2`            | `7 / 2`                     |
| Modulo          | `%`                  | `mod`                       |
| And / Or / Not  | `&&` `\|\|` `!`      | `&&` `\|\|` `not`           |
| String concat   | `+` (Java)           | `++`                        |
| Cons (prepend)  | —                    | `1 : [2,3]`                 |
| Append lists    | —                    | `[1] ++ [2]`                |
| Conditional     | `c ? a : b`          | `if c then a else b`        |
| Lambda          | `x -> x + 1` (Java)  | `\x -> x + 1`               |
| Define function | `int f(int x) {...}` | `f x = x + 1`               |
| Call function   | `f(1, 2)`            | `f 1 2`                     |

- `else` is always required, and both branches must have the same type.
- Function call is just a space: `f x y`. It binds tighter than any operator: `square 3 + 1` = `10`.
- `f $ g x` = `f (g x)` (saves parentheses).
- Operator as a function: `(+) 1 2`; function as an operator: ``7 `div` 2``.

## Types
- `Bool`, `Char`, `String` (= `[Char]`), `Float`, `Double`
- `Int`: bounded like C's `long` (usually 64-bit); `Integer`: unbounded (BigInteger)

## Bindings & Functions
```haskell
x = 1 + 2
:t x                     -- x :: Num a => a   (:t shows a type in ghci)
square x = x * x
square                   -- error: functions aren't in Show, so they can't be printed
square 4.0               -- 16.0
sumOfSquares x y = square x + square y

square :: Num a => a -> a    -- optional signature; "Num a =>" = a must be a Num (like <T extends Num>)

sign x                   -- guards: like an if / else-if chain
  | x > 0     = 1
  | x < 0     = -1
  | otherwise = 0

g x = y + 1 where y = x * 2   -- local definition (also: let ... in ...)
```
- Built-ins: `div`, `mod`, `map`, `filter`, `foldr`, `foldl`, `length`, `reverse`, `take`, `drop`, `zip`, `sum`

## Type Classes
| Java    | Interface<br>(Comparable) | Class<br>(Integer) |
| ------- | ------------------------- | ------------------ |
| Haskell | Type Class<br>(Ord)       | type<br>(Integer)  |

| Class        | Provides                        | Example instances    |
| ------------ | ------------------------------- | -------------------- |
| `Eq`         | `==`, `/=`                      | most types           |
| `Ord`        | `<`, `>`, `compare`, `max`      | `Int`, `Char`        |
| `Show`       | `show` (≈ `toString()`)         | most non-functions   |
| `Num`        | `+`, `-`, `*`, `abs`            | `Int`, `Double`      |
| `Integral`   | `div`, `mod`                    | `Int`, `Integer`     |
| `Fractional` | `/`                             | `Float`, `Double`    |

**Hierarchy** (subclass requires superclass, like `interface Ord extends Eq`; full diagram on Brightspace).

## Recursion & Pattern Matching
```haskell
main = do
	print (square 4)          -- 16
	print (fact 5)            -- 120

square x = x * x

-- recursive function (if/else style):
fact n = if n == 0 then 1 else n * fact (n-1)

{- pattern matching style (an alternative; defining fact twice in one file is an error):
fact 0 = 1              -- base case
fact n = n * fact (n-1) -- recursive case
-}
```
- Parenthesis on `n-1` necessary, because functions have higher precedence than operators.
- Types can't be printed from code; `:t` is a GHCi command, typed at the `ghci>` prompt:
```haskell
ghci> :t square
square :: Num a => a -> a
ghci> :t fact
fact :: (Eq t, Num t) => t -> t
```
- From the types above,
	- The type of the square function is: "a function that takes an `a` and returns an `a`, where `a` is a `Num`"
	- The type of the fact function is: "a function that takes a `t` and returns a `t`, where `t` is an instance of both `Eq` (needed for `==`) and `Num`"

## Lambdas
```haskell
f = \x y -> x + y
:t f -- Num a => a -> a -> a
(\x -> x + 1) 10 -- 11
```
- Lambdas require at least one parameter.

## Lists
- Lists: `head`, `tail`, `null`, `!!` (index: `[10,20] !! 1` → `20`)
- **Some functions on lists built into Haskell**
```haskell
main = do
	print [1,2,3]
	print [3..7]    -- [3,4,5,6,7]
	print [3,5..13] -- [3,5,7,9,11,13] ; disclosing a pattern
	let lst = [5,7,8,10,9,12] -- local identifier
	print (head lst)     -- 5 (like car)
	print (tail lst)     -- [7,8,10,9,12] (like cdr)
	print (take 3 lst)   -- [5,7,8]
	print (drop 2 lst)   -- [8,10,9,12]
	print (length lst)   -- 6
	print (reverse lst)  -- [12,9,10,8,7,5] -> a new list; lst itself is immutable and unchanged
	print (map succ lst) -- [6,8,9,11,10,13]
	print (map (\x -> 2 * x) lst) -- [10,14,16,20,18,24]
```
### Writing Functions On Lists:
```haskell
len lst = if lst == [] then 0 else 1 + (len (tail lst))  -- (== [] requires Eq a; null lst avoids that)
-- with pattern matching: 
len [] = 0
len lst = 1 + (len (tail lst))

-- with 'better' pattern matching: 
len [] = 0
len (x:xs) = 1 + len xs -- x is the head, xs is the tail (possibly empty list)

len [] = 0
len (_:xs) = 1 + len xs -- x in the previous iteration isn't used.
```
### Class Parodies Of Functions:
``` haskell
mymap :: (a -> b) -> [a] -> [b]
-- that is: mymap takes two inputs: a function from a to b, and a list of a, and returns a list of b

mymap _ [] = []                     -- uses `_` to indicate the function doesn't matter for an empty list
mymap f (x:xs) = (f x):(mymap f xs) -- using cons operator `:`

sorted :: Ord a => [a] -> Bool -- a must be an Ord class datatype so that it's comparable.
sorted [] = True  -- empty list always sorted
sorted [_] = True -- list of one elt always sorted
sorted (x:y:xs) = x <= y && sorted (y:xs) -- a list of at-least 2 elts
```

## Higher-Order Functions
### Function Composition
- `(f . g) x` = `f (g x)`: apply `g`, then `f`.
```haskell
(square . (+1)) 2        -- 9
```
### zipWith
- `zipWith f xs ys` combines two lists element by element with `f`; stops at the shorter list.
```haskell
zipWith (+) [1,2,3] [10,20,30]   -- [11,22,33]
zip [1,2,3] "ab"                 -- [(1,'a'),(2,'b')]
```

## Currying & Partial Application
- Every function takes **exactly one** argument. `add x y` is a function that returns a function.
	- `a -> a -> a` means `a -> (a -> a)`.
```haskell
addNoncurried :: (Int, Int) -> Int
addNoncurried (x, y) = x + y

-- We can think of this as a function of two int parameters that returns an Int.
-- But really, it is a function of a single Int parameter that returns a function that itself has a single Int parameter and which returns an Int.
addCurried :: Int -> Int -> Int
addCurried x y = x + y
```
- **Partial application:** pass fewer arguments to get a new function.
```haskell
add x y = x + y
add3 = add 3             -- add3 10 = 13
map (add 1) [1, 2, 3]    -- [2, 3, 4]
map (*2) [1, 2, 3]       -- [2, 4, 6]  "section": partially applied operator
```
- Built in: `curry :: ((a, b) -> c) -> a -> b -> c` and `uncurry :: (a -> b -> c) -> (a, b) -> c`

## Parametric Polymorphism (Haskell)
``` haskell
main = do
	print (identity 10)       -- 10
	print (identity "hello")  -- "hello"

identity :: a -> a
identity x = x
-- a is the type parameter (type variable); x is an ordinary value parameter.
```
- Same idea as Java generics: `<T> T identity(T x) { return x; }`

## Lazy Evaluation
- Normal order, call-by-need: expressions are not evaluated until needed.
- Evident in output: an error in an unused expression never shows up; an error only appears when (and if) the bad value is actually used.
#### Example:
```haskell
main = do
	print (first (20 `div` 6) (20 `div` 0)) -- 3

first x y = x
```
This doesn't run into the div by zero error, because the second argument `` 20 `div` 0 `` is never evaluated because it's not needed.

#### Example2:
```haskell
main = do
	let lst = [1, 2, 20 `div` 6, 20 `div` 0]
	print (take 3 lst)  -- [1,2,3]
	print (length lst)  -- 4 (counts elements without evaluating them)
	print (lst !! 3)    -- crashes here: divide by zero
```
Building the list doesn't run into the div by zero error. It doesn't need to evaluate the elements yet; it's just storing the (unevaluated) expressions.

### Infinite Lists
- Laziness allows infinite lists: elements are obtained as needed.
```haskell
main = do
	print (take 3 [1..])             -- [1,2,3]
	let positives = [1..]            -- infinite list
	print (take 3 (drop 4 positives)) -- [5,6,7]
	let ones = [1,1..]               -- infinite list of ones
	print (take 5 ones)              -- [1,1,1,1,1]
	let positiveOdds = [1,3..]       -- infinite list of only odd nums
	print (take 4 positiveOdds)      -- [1,3,5,7]

-- infinite list of Fibonacci numbers, using zipWith:
fibs = 0 : 1 : zipWith (+) fibs (tail fibs)
-- take 8 fibs  -- [0,1,1,2,3,5,8,13]
```
# Prolog:
- **Terms:**
	- Database: 
		- facts and rules
	- Facts:
		- Statement we claim to be true
	- Rules:
		- 
- Syntax:
	- All statements end with `.`
	- **Variable**: Identifier starting with uppercase letter.
	- **Atom/Constant**: Identifier starting with a lowercase letter or `_`
	- **Conditionals**: `if` is `:-`
	- **Logical Operators**:
		- `,` is `and` (and operator)
		- `\` is `!`/`not` (negation operator)
		- `=` is `==` (equality operator)
	- **Lists (Scheme style)**:
		- `([X | B])`; `X` is the car of the list, `B` is the cdr of the list.
`Facts:`
``` prolog
male(bob).
male(john).
male(trevor).
male(mark).
male(james).

female(alice).
female(eve).

parent(bob, john).
parent(alice, john).
parent(bob, eve).
parent(eve, trevor).
parent(eve, mark).
parent(mark, james).
```
- `bob` and `alice` are examples of **atoms/constants**
`Queries (using above):`
```prolog
male(alice) % false
male(adam) % false
male(bob) % true
% returns multiple values for which X is true.
female(X) % X = alice \n X = eve

parent(eve, Child) % Child = mark \n Child = trevor
```
- `X` and `Child` are examples of **variables**
`Rules (considering above):`
```
mother(X,Y) :- parent(X, Y) , female(X).
% below checks that X and Y share the same parent and that X and Y are not equal.
siblings(X, Y) :- parent(P, X) , parent (P, Y), X \= Y.
```
- Checks if `X` is the parent of `Y` and `X` is female.
`Queries (using above):`
```prolog
mother(eve, Child) % Child = mark \n Child = trevor
```

`Recursive Rule:`
```prolog
ancestor(X, Y) :- parent(X, Y). % base case
ancestor(X, Y) :- parent(X, Z), ancestor(Z, Y). % recursive case
```

`Lists:`
```prolog
% A predicate on lists (fact):
contains([X | _], X)
% if the first element is the thing we are searching for for, then contains is true.
contains([_ | Rest], X) :- contains(Rest, X).
% if the first element is not X, search in the rest of the list. Note that the Rest is a list.
% notice that none of hte cases match the empty list, so contains([], anything) will never be true.
```

`Query On Lists:`
```prolog
contains([4,2,6,3,6,4], 6). % true \n true
contains([4,2,6,3,6,4], 7). % false
```
- first query will return `true` twice, because `6` appears in the list twice.