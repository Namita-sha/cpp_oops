# C++ OOPs — Master Quiz (Beginner → FAANG/MNC Advanced)

**How to use this:** Attempt every question WITHOUT looking at the answer key first. Mark the ones you got wrong or guessed. Redo this file after 2-3 days — if you clear it twice in a row cold, OOPs is done for interviews and assessments.

All questions are MCQ (A–D). Answer key + explanations are at the very end so you can self-test honestly.

---

## SECTION A — Beginner (Foundations)

**Q1.** Which of these is NOT a pillar of OOP?
A) Encapsulation B) Polymorphism C) Compilation D) Inheritance

**Q2.** Default access specifier for members of a `class` in C++ is:
A) public B) private C) protected D) none, must be specified

**Q3.** Default access specifier for members of a `struct` in C++ is:
A) public B) private C) protected D) depends on compiler

**Q4.** What is "abstraction" in OOP best described as?
A) Hiding data using access specifiers only
B) Showing only essential features and hiding implementation details
C) Creating multiple objects of a class
D) Using functions with the same name

**Q5.** A class with at least one pure virtual function is called:
A) Concrete class B) Abstract class C) Friend class D) Static class

**Q6.** Which keyword is used to inherit a class in C++?
A) extends B) implements C) : (colon) D) inherits

**Q7.** An object is:
A) A blueprint for a class
B) An instance of a class
C) A function inside a class
D) A type of constructor

**Q8.** Which of the following correctly creates an object `obj` of class `Car`?
A) `Car obj();` B) `Car obj;` C) `new Car -> obj;` D) `object Car obj;`

**Q9.** What does encapsulation primarily achieve?
A) Faster execution
B) Bundling data and methods together, restricting direct access to data
C) Multiple inheritance
D) Operator overloading

**Q10.** Which access specifier makes a member accessible only within the same class?
A) public B) protected C) private D) friend

**Q11.** Constructors are called automatically when:
A) A class is declared
B) An object is created
C) A destructor is called
D) A header file is included

**Q12.** A destructor:
A) Can take arguments
B) Can be overloaded
C) Has the same name as the class prefixed with `~`
D) Must return an integer

**Q13.** Which of these is true about a default constructor?
A) It always takes one argument
B) It is provided by the compiler ONLY if you write no constructor yourself
C) It can never be written manually
D) It cannot initialize members

**Q14.** Function overloading is an example of:
A) Runtime polymorphism
B) Compile-time polymorphism
C) Inheritance
D) Encapsulation

**Q15.** What will `sizeof(EmptyClass)` return for a completely empty class in C++?
A) 0 B) 1 C) 4 D) Compiler error

---

## SECTION B — Intermediate

**Q16.** What is the `this` pointer?
A) A pointer to the base class
B) A pointer to the current object, implicitly passed to non-static member functions
C) A static pointer shared by all objects
D) A pointer only used in destructors

**Q17.** Which of the following CANNOT be declared `static`?
A) Member function B) Data member C) Constructor D) Local variable in a member function

**Q18.** Static data members are:
A) Created separately for every object
B) Shared across all objects of the class
C) Destroyed when any one object is destroyed
D) Not allowed in C++

**Q19.** A friend function of a class:
A) Is a member function
B) Can access private and protected members of that class
C) Is inherited by derived classes
D) Must be declared inside every derived class too

**Q20.** If class A is a friend of class B, then:
A) B is automatically a friend of A (mutual)
B) Friendship is one-directional unless explicitly declared both ways
C) A becomes a base class of B
D) A can no longer access its own private members

**Q21.** Which operators CANNOT be overloaded in C++?
A) + and - B) [] and () C) `::`, `.`, `.*`, `?:`  D) << and >>

**Q22.** For operator overloading, which operators MUST be overloaded as member functions (not as free/friend functions)?
A) + and - B) `=`, `[]`, `()`, `->` C) << and >> D) == and !=

**Q23.** Why is `operator<<` (for `cout`) usually overloaded as a friend function, not a member function?
A) Because friend functions are faster
B) Because the left operand must be `ostream&`, not the class object, so it can't be a member
C) Because member operators can't return references
D) There is no real reason, it's just convention

**Q24.** In public inheritance, a `protected` member of the base class becomes, in the derived class:
A) public B) protected C) private D) inaccessible

**Q25.** In **private** inheritance, a `public` member of the base class becomes, in the derived class:
A) public B) protected C) private D) inaccessible

**Q26.** In **protected** inheritance, a `public` member of the base becomes:
A) public B) protected C) private D) inaccessible

**Q27.** A `const` member function:
A) Cannot modify any member of the class unless the member is `mutable`
B) Cannot be called on a non-const object
C) Must return a const value
D) Cannot take parameters

**Q28.** What does the `mutable` keyword allow?
A) A member to be modified even inside a const member function
B) A function to be overloaded
C) A class to be inherited multiple times
D) A pointer to change its address

**Q29.** Copy constructor is invoked when:
A) An object is assigned to another already-existing object using `=`
B) A new object is initialized from an existing object (pass by value, return by value, or direct copy-init)
C) Only when explicitly called by name
D) Never in modern C++

**Q30.** What is the default behavior of the compiler-generated copy constructor?
A) Deep copy of all members
B) Shallow (member-wise) copy of all members
C) It doesn't generate one unless asked
D) It throws a compile error always

**Q31.** Why is a **shallow copy** dangerous for classes holding raw pointers (e.g., dynamically allocated memory)?
A) It's slower than deep copy
B) Two objects end up pointing to the same memory, causing double-free / dangling pointer issues
C) It doesn't copy the vtable
D) It is not actually dangerous

**Q32.** Which special member function is invoked in `Obj a = b;` where `a` doesn't exist yet, vs `a = b;` where `a` already exists?
A) Both call copy constructor
B) `Obj a = b;` calls copy constructor, `a = b;` calls copy assignment operator
C) Both call copy assignment operator
D) `a = b;` calls the destructor first

**Q33.** Runtime polymorphism in C++ is achieved through:
A) Function overloading
B) Virtual functions + base class pointer/reference to derived object
C) Templates
D) Static functions

**Q34.** A virtual function is resolved at:
A) Compile time, using the static type of the pointer/reference
B) Runtime, using the dynamic (actual) type of the object
C) Link time
D) Preprocessing time

**Q35.** What mechanism does the compiler use internally to implement virtual functions?
A) A hash map of function names
B) A virtual table (vtable) and a hidden vptr in each object
C) Macro substitution
D) Function overloading resolution

**Q36.** Function overriding requires:
A) Same function name, same parameters, base function must be virtual
B) Same function name, different parameters
C) Different function name, same parameters
D) The base function must be static

**Q37.** Which of these is TRUE about constructors and inheritance?
A) Constructors are inherited like normal member functions
B) Constructors are NOT inherited (except via explicit `using Base::Base;` in C++11+)
C) A derived class can never have its own constructor if the base has one
D) Base class constructor runs after derived class constructor

**Q38.** Order of constructor calls when a derived object is created:
A) Derived class constructor first, then base class constructor
B) Base class constructor first, then derived class constructor
C) Both run simultaneously
D) Order is undefined/compiler-dependent

**Q39.** Order of destructor calls when a derived object is destroyed:
A) Same order as construction (base first, then derived)
B) Reverse order of construction (derived first, then base)
C) Random order
D) Only the derived destructor runs

**Q40.** What is "method hiding" (name hiding) in C++?
A) Making a method private in a derived class
B) When a derived class declares a function with the same name as a base function (even with different parameters), it hides ALL overloads of that name from the base class, unless you use `using Base::func;`
C) A synonym for overriding
D) Something that only happens with virtual functions

---

## SECTION C — Advanced

**Q41.** Why must a base class destructor be declared `virtual` if you intend to delete a derived object through a base class pointer?
A) It's not actually necessary, it's just good style
B) Without it, only the base class destructor runs (undefined behavior / resource/memory leak of derived members)
C) It makes the destructor run faster
D) It's required by the C++ standard for all classes

**Q42.** Can a constructor be virtual in C++?
A) Yes, always
B) No — at the time the constructor runs, the vtable/object type isn't fully established yet, so virtual constructors don't exist (the "virtual constructor idiom" using clone() is the workaround)
C) Yes, but only in abstract classes
D) Yes, but only the default constructor

**Q43.** What happens if you call a virtual function from within a base class constructor?
A) It calls the derived class's overridden version (dynamic dispatch)
B) It calls the base class's own version — polymorphism does NOT work inside constructors because the derived part of the object isn't constructed yet
C) It causes a compilation error
D) It causes a runtime crash always

**Q44.** Same question but for destructors — calling a virtual function inside a base class destructor:
A) Calls the derived version
B) Calls the base version only — because by the time the base destructor runs, the derived part has already been destroyed
C) Is illegal
D) Depends on compiler flags

**Q45.** What is the Diamond Problem in multiple inheritance?
A) A performance issue with large classes
B) When a class inherits from two classes that both inherit from a common base, causing ambiguous duplicate copies of the common base's members
C) A naming convention issue
D) An issue only in Java, not C++

**Q46.** How is the Diamond Problem solved in C++?
A) It cannot be solved
B) Using `virtual` inheritance for the common base class
C) By renaming member functions
D) By using interfaces instead of classes

**Q47.** Pure virtual function syntax `virtual void foo() = 0;` means:
A) The function has no implementation anywhere and can never be defined
B) The class becomes abstract; BUT you can still provide a definition for `foo()` outside the class, callable explicitly via `Base::foo()`
C) It's a syntax error
D) It's only for templates

**Q48.** Can an abstract class have a constructor and data members?
A) No, abstract classes can't have constructors
B) Yes — abstract classes can have constructors, data members, and even non-pure member functions; you just can't instantiate the class directly
C) Only static members are allowed
D) Only if it has no pure virtual functions

**Q49.** What is object slicing?
A) Splitting an object into multiple threads
B) When a derived object is assigned/copied into a base class object (by value), the derived-specific part is "sliced off," losing that data
C) A technique to reduce object size
D) An error that always crashes the program

**Q50.** How do you AVOID object slicing when working with polymorphic hierarchies?
A) Use base class objects by value
B) Use pointers or references to the base class, not pass-by-value
C) Avoid inheritance entirely
D) Make all functions static

**Q51.** Default arguments in virtual functions are resolved:
A) Dynamically, based on the actual object type (like the function call itself)
B) Statically, based on the STATIC type of the pointer/reference used to call it — this is a classic interview trap
C) Randomly at runtime
D) They cause a compile error

**Q52.** What are covariant return types?
A) Two functions with the same name but different return types in unrelated classes
B) An overriding function in a derived class is allowed to return a pointer/reference to a MORE DERIVED type than the base function, as long as it's still related by inheritance
C) A type of template specialization
D) Not allowed in C++

**Q53.** The "Rule of Three" states that if you define ANY ONE of the following for a class, you likely need all three:
A) Constructor, destructor, static function
B) Destructor, copy constructor, copy assignment operator
C) Default constructor, parameterized constructor, friend function
D) Move constructor, virtual function, static member

**Q54.** The "Rule of Five" (C++11+) extends Rule of Three by adding:
A) Move constructor and move assignment operator
B) Two more destructors
C) Two more friend functions
D) Template constructors

**Q55.** What is "Rule of Zero"?
A) Never write any special member functions — design classes so resource management is handled entirely by members like smart pointers/containers, letting the compiler generate everything
B) Always write zero constructors
C) A rule that says classes must have zero data members
D) A deprecated C++98 rule

**Q56.** `std::unique_ptr` provides:
A) Shared ownership with reference counting
B) Exclusive ownership of a resource; cannot be copied, only moved
C) A raw pointer wrapper with no ownership semantics
D) Automatic garbage collection like Java

**Q57.** `std::shared_ptr` uses what mechanism to manage the object's lifetime?
A) Mark-and-sweep garbage collection
B) Reference counting — object destroyed when the last shared_ptr owning it is destroyed/reset
C) Weak references only
D) Manual `delete` calls

**Q58.** What is `std::weak_ptr` primarily used for?
A) To increase the reference count of a shared_ptr
B) To break circular references between shared_ptrs, without contributing to the reference count
C) To replace unique_ptr
D) To make a pointer immutable

**Q59.** Move semantics (`std::move`, rvalue references `&&`) exist primarily to:
A) Make copying always faster automatically
B) Allow "stealing" resources from temporary/expiring objects instead of deep-copying them, improving performance
C) Replace pointers entirely
D) Enable multiple inheritance

**Q60.** `std::move(x)`:
A) Actually moves `x` immediately
B) Is just a cast to an rvalue reference — it doesn't move anything by itself; it enables move semantics IF the receiving function/constructor uses it
C) Deletes `x`
D) Copies `x` to a new location

**Q61.** RAII (Resource Acquisition Is Initialization) means:
A) Resources are acquired in the destructor and released in the constructor
B) Resources are acquired in the constructor and automatically released in the destructor, tying resource lifetime to object lifetime
C) A pattern only used for file handling
D) A Java-only concept

**Q62.** What happens if an exception is thrown inside a constructor?
A) The object is considered fully constructed and its destructor will be called
B) The object is NOT considered constructed, so its destructor is NOT called — but destructors of already-fully-constructed member subobjects and base classes ARE called
C) The program terminates immediately, no destructors run at all
D) The constructor retries automatically

**Q63.** Can a class have a `private` constructor? What's a common use case?
A) No, constructors must always be public
B) Yes — commonly used in the Singleton pattern to prevent external code from creating instances directly
C) Yes, but then the class can never be instantiated at all
D) Only abstract classes can have private constructors

**Q64.** What does `= delete` on a special member function do (e.g., `Foo(const Foo&) = delete;`)?
A) Removes the function from memory at runtime
B) Explicitly disables that function — any attempt to use it is a compile-time error (commonly used to make a class non-copyable)
C) Marks it as deprecated only
D) Is the same as not declaring it at all

**Q65.** What does `= default` do?
A) Sets default argument values
B) Explicitly asks the compiler to generate the default implementation of that special member function, even if you've defined other constructors that would normally suppress it
C) Deletes the function
D) Only works on constructors, not destructors

---

## SECTION D — Twisted / Output-Prediction (the real interview traps)

**Q66.** 
```cpp
class Base {
public:
    Base() { print(); }
    virtual void print() { cout << "Base\n"; }
};
class Derived : public Base {
public:
    void print() override { cout << "Derived\n"; }
};
int main() { Derived d; }
```
What is printed?
A) Derived B) Base C) Both D) Compile error

**Q67.**
```cpp
class A {
public:
    virtual void show(int x = 10) { cout << "A::show " << x << endl; }
};
class B : public A {
public:
    void show(int x = 20) override { cout << "B::show " << x << endl; }
};
int main() {
    A* a = new B();
    a->show();
}
```
Output?
A) B::show 20 B) B::show 10 C) A::show 10 D) A::show 20

**Q68.**
```cpp
class Animal {
public:
    void speak() { cout << "Animal speaks\n"; }
};
class Dog : public Animal {
public:
    void speak() { cout << "Dog barks\n"; }
};
int main() {
    Animal* a = new Dog();
    a->speak();
}
```
Output? (Note: `speak` is NOT virtual)
A) Dog barks B) Animal speaks C) Both D) Compile error

**Q69.**
```cpp
class Base {
public:
    ~Base() { cout << "Base destroyed\n"; }
};
class Derived : public Base {
public:
    ~Derived() { cout << "Derived destroyed\n"; }
};
int main() {
    Base* b = new Derived();
    delete b;
}
```
Output? (Note: destructor is NOT virtual)
A) "Derived destroyed" then "Base destroyed" B) Only "Base destroyed" (undefined behavior technically, but this is what typically happens) C) Only "Derived destroyed" D) Compile error

**Q70.**
```cpp
class A {
    int x;
public:
    A(int val) : x(val) { cout << "A(" << x << ")\n"; }
};
class B : public A {
    int y;
public:
    B(int val) : y(val), A(val * 2) { cout << "B(" << y << ")\n"; }
};
int main() { B b(5); }
```
What order does the initialization actually happen in (regardless of the order written in the initializer list)?
A) y first, then A(val*2) — because that's the order written
B) A(val*2) first (base classes always initialize before derived members), then y — the WRITTEN ORDER in the init list is ignored; actual order follows declaration order (base class, then member declaration order)
C) Random order
D) Compile error because A is not listed first

**Q71.**
```cpp
class Base {
public:
    Base() { cout << "Base "; }
    Base(const Base&) { cout << "BaseCopy "; }
};
class Derived : public Base {
public:
    Derived() { cout << "Derived "; }
};
void func(Base b) { }
int main() {
    Derived d;
    func(d);
}
```
What prints, and what important concept does `func(d)` demonstrate?
A) "Base Derived" only — no slicing occurs
B) "Base Derived BaseCopy" — object slicing occurs: only the Base part of `d` is copied into parameter `b`
C) "Derived" only
D) Compile error, cannot pass Derived where Base is expected

**Q72.**
```cpp
class Base {
public:
    virtual void greet() = 0;
    void hello() { greet(); cout << " from Base::hello\n"; }
};
class Derived : public Base {
public:
    void greet() override { cout << "Hi"; }
};
int main() {
    Derived d;
    d.hello();
}
```
Output?
A) Compile error, can't call pure virtual indirectly
B) "Hi from Base::hello"
C) Runtime crash
D) Nothing prints

**Q73.**
```cpp
class A {
public:
    static int count;
    A() { count++; }
};
int A::count = 0;
int main() {
    A a1, a2, a3;
    cout << A::count;
}
```
Output?
A) 0 B) 1 C) 3 D) Compile error, static members can't be initialized like this

**Q74.**
```cpp
class Base {
public:
    void show() { cout << "Base::show\n"; }
};
class Derived : private Base {
public:
    void callShow() { show(); }
};
int main() {
    Derived d;
    d.show();  // line X
}
```
What happens at line X?
A) Prints "Base::show" normally
B) Compile error — `show()` becomes private in Derived due to private inheritance, so it's inaccessible from outside Derived (but `callShow()` inside the class CAN call it)
C) Runtime error
D) Prints nothing

**Q75.**
```cpp
class A {
public:
    A() { cout << "A "; }
    virtual ~A() { cout << "~A "; }
};
class B : public A {
public:
    B() { cout << "B "; }
    ~B() { cout << "~B "; }
};
int main() {
    A* p = new B();
    delete p;
}
```
Output?
A) A B ~A B) A B ~B ~A C) A B ~A ~B D) B A ~B ~A

**Q76.**
```cpp
class Base {
public:
    void foo(int x) { cout << "Base::foo(int)\n"; }
};
class Derived : public Base {
public:
    void foo(double x) { cout << "Derived::foo(double)\n"; }
};
int main() {
    Derived d;
    d.foo(5);  // passing an int
}
```
Output?
A) "Base::foo(int)" — because 5 is an int, the compiler picks the best match B) "Derived::foo(double)" — because Derived::foo hides ALL Base::foo overloads (name hiding), the int gets implicitly converted to double C) Compile error, ambiguous call D) Both functions get called

**Q77.**
```cpp
class A {
public:
    A() { cout << "A"; }
};
class B {
public:
    B() { cout << "B"; }
};
class C : public A, public B {
public:
    C() { cout << "C"; }
};
int main() { C c; }
```
Output?
A) CBA B) ABC C) BAC D) CAB

**Q78.**
```cpp
class Base {
protected:
    int x = 5;
};
class Derived : public Base {
public:
    void print() { cout << x; }
};
int main() {
    Derived d;
    d.print();
    cout << d.x;  // line X
}
```
What happens?
A) Both lines print 5 fine
B) `d.print()` prints 5 fine, but line X is a compile error — `x` is protected, not accessible from outside the class hierarchy (main() is not part of it)
C) Both lines are compile errors
D) Runtime error on line X

**Q79.**
```cpp
class Test {
public:
    Test() { cout << "Constructor\n"; }
    Test(const Test& t) { cout << "Copy Constructor\n"; }
    Test& operator=(const Test& t) { cout << "Assignment Operator\n"; return *this; }
};
int main() {
    Test t1;
    Test t2 = t1;   // line A
    Test t3;
    t3 = t1;        // line B
}
```
What prints for line A and line B respectively?
A) Both print "Assignment Operator"
B) Line A prints "Copy Constructor" (it's initialization, not assignment, despite the `=` syntax); Line B prints "Assignment Operator" (t3 already exists)
C) Both print "Copy Constructor"
D) Compile error on line A

**Q80.**
```cpp
class Shape {
public:
    virtual double area() const { return 0; }
};
class Circle : public Shape {
    double r;
public:
    Circle(double r) : r(r) {}
    double area() const override { return 3.14 * r * r; }
};
int main() {
    Shape s = Circle(5);   // note: by value, not pointer
    cout << s.area();
}
```
Output?
A) 78.5 (Circle's area) — polymorphism works fine
B) 0 — object slicing occurs since `s` is a `Shape` by value, so it only ever holds the `Shape` part; `area()` resolves to `Shape::area()`
C) Compile error
D) Undefined/random value

**Q81.**
```cpp
class Base {
public:
    virtual Base* clone() { cout << "Base clone\n"; return new Base(*this); }
};
class Derived : public Base {
public:
    Derived* clone() override { cout << "Derived clone\n"; return new Derived(*this); }
};
```
This pattern (overriding with a MORE DERIVED return type) is called:
A) Illegal in C++, won't compile
B) Covariant return type — legal because Derived* is-a Base*
C) Operator overloading
D) Function hiding

**Q82.**
```cpp
class A {
public:
    A(int x) { cout << "A(int)\n"; }
    explicit A(double x) { cout << "A(double)\n"; }
};
void func(A a) { }
int main() {
    func(5);      // line 1
    func(5.5);    // line 2 — will this compile?
}
```
What happens?
A) Both lines compile fine, implicit conversion works for both
B) Line 1 compiles fine (implicit int→A conversion allowed). Line 2 is a COMPILE ERROR — `explicit` blocks the implicit conversion from double to A via that constructor
C) Both lines are compile errors
D) Line 2 compiles, line 1 doesn't

**Q83.**
```cpp
class Base {
public:
    virtual void f() { cout << "Base::f\n"; }
};
class Derived : public Base {
public:
    void f() { cout << "Derived::f\n"; }
    void f(int x) { cout << "Derived::f(int)\n"; }  // overload, not override
};
int main() {
    Base* b = new Derived();
    b->f();       // line 1
    // b->f(5);   // would this compile if uncommented?
}
```
What about `b->f()` and the commented `b->f(5)`?
A) `b->f()` prints "Derived::f" (virtual dispatch works). `b->f(5)` would be a COMPILE ERROR because `Base*` type has no `f(int)` overload visible — the static type of `b` is `Base*`, and only `Base`'s interface is visible at compile time
B) Both work fine because Derived is the actual object
C) Compile error on line 1
D) `b->f(5)` calls Base::f() ignoring the int

**Q84.**
```cpp
struct Base {
    int x = 1;
};
struct Derived : Base {
    int x = 2;
};
int main() {
    Derived d;
    Base* b = &d;
    cout << b->x << " " << d.x << " " << d.Base::x;
}
```
Output? (Note: NOT virtual, this is data member hiding, not overriding — data members are never polymorphic)
A) 2 2 2 B) 1 2 1 C) 1 1 1 D) 2 2 1

**Q85.**
```cpp
class Base {
public:
    Base() { cout << "Base ctor\n"; }
    ~Base() { cout << "Base dtor\n"; }
};
class Derived : public Base {
public:
    Derived() { throw runtime_error("oops"); }
};
int main() {
    try {
        Derived d;
    } catch (...) {
        cout << "caught\n";
    }
}
```
Output?
A) "Base ctor" then "Base dtor" then "caught" — base fully constructed so its destructor runs during stack unwinding, even though Derived's constructor never finished
B) "Base ctor" then "caught" only — no destructor runs
C) Program crashes, exception can't be caught
D) "caught" only, base constructor never printed

**Q86.**
```cpp
class Singleton {
private:
    Singleton() {}
    static Singleton* instance;
public:
    static Singleton* getInstance() {
        if (!instance) instance = new Singleton();
        return instance;
    }
};
Singleton* Singleton::instance = nullptr;
int main() {
    Singleton* s1 = Singleton::getInstance();
    Singleton* s2 = Singleton::getInstance();
    cout << (s1 == s2);
}
```
Output?
A) 0 B) 1 C) Compile error, constructor is private D) Runtime crash

**Q87.**
```cpp
class A {
public:
    A() { f(); }
    virtual void f() { cout << "A::f\n"; }
};
class B : public A {
    int val = 100;
public:
    void f() override { cout << "B::f, val=" << val << "\n"; }
};
int main() { B b; }
```
Output? (combines two twists: virtual-in-constructor + member init order)
A) "B::f, val=100" B) "A::f" — because A's constructor runs before B's members are initialized, calling f() here invokes A's own version, NOT B's (even though f is virtual) C) "B::f, val=0" D) Compile error

**Q88.**
```cpp
class Base {
public:
    void print() { cout << "Base print\n"; }
    virtual void show() { cout << "Base show\n"; print(); }
};
class Derived : public Base {
public:
    void print() { cout << "Derived print\n"; }  // NOT virtual, hides Base::print only when called on Derived type directly
};
int main() {
    Base* b = new Derived();
    b->show();
}
```
Output?
A) "Base show" then "Derived print" B) "Base show" then "Base print" — because `print()` is not virtual, the call inside `show()` binds statically to `Base::print()` regardless of actual object type C) "Derived print" only D) Compile error

**Q89.**
```cpp
class A {
public:
    A(int x) { cout << "A(int)\n"; }
};
class B : public A {
public:
    // no constructor defined at all
};
int main() {
    B b(5);   // does this compile?
}
```
A) Compiles fine — constructors ARE inherited automatically in C++
B) Compile error — B has no matching constructor; A's constructor is not automatically inherited (there's no default constructor A() either, since A(int) suppresses it), so B has no way to construct with an int UNLESS you add `using A::A;` in B
C) Compiles but calls A() default constructor
D) Compiles and ignores the argument

**Q90.**
```cpp
class Base {
public:
    virtual void func() const { cout << "Base::func const\n"; }
};
class Derived : public Base {
public:
    void func() { cout << "Derived::func non-const\n"; }  // missing const!
};
int main() {
    Base* b = new Derived();
    b->func();
}
```
Output? (subtle: does Derived::func actually override Base::func?)
A) "Derived::func non-const" B) "Base::func const" — this is NOT an override at all (different signature due to missing `const`), it's a completely separate, unrelated function that just happens to share a name; virtual dispatch still finds Base's version C) Compile error D) Both print

---

## SECTION E — Lightning Round (True / False)

**Q91.** A class can have multiple destructors (overloaded). — True / False

**Q92.** Private members of a base class are accessible in a derived class directly by name (not via inherited public/protected functions). — True / False

**Q93.** `friend` functions can be virtual. — True / False

**Q94.** In C++, all member functions are virtual by default (like Java/Python). — True / False

**Q95.** A pure virtual function can have a body/definition. — True / False

**Q96.** Static member functions can access non-static members directly without an object. — True / False

**Q97.** An abstract class in C++ can have a fully implemented (non-pure) function. — True / False

**Q98.** Multiple inheritance is allowed in C++ but not in Java (Java allows multiple interface implementation instead). — True / False

**Q99.** `std::shared_ptr` copies increase the reference count; `std::unique_ptr` cannot be copied at all. — True / False

**Q100.** Overloading changes the return type alone (same name, same parameters, different return type) and the compiler can tell them apart. — True / False

**Q101.** A derived class can reduce (restrict) the accessibility of a virtual function it overrides — e.g., override a `public virtual` function as `private` in the derived class. — True / False

**Q102.** `this` pointer can be `nullptr` inside a member function in some (undefined-behavior-adjacent) cases, like calling a non-virtual member function through a null pointer that never touches `this`. — True / False

**Q103.** Constructors can be declared `virtual` but destructors cannot. — True / False

**Q104.** Templates and virtual functions can be combined — a class template can have virtual member functions. — True / False

**Q105.** Diamond inheritance ambiguity can be resolved using the scope resolution operator (`Derived::Base1::x`) even without virtual inheritance. — True / False

---

# ANSWER KEY & EXPLANATIONS

### Section A
1. C — Compilation is not an OOP pillar (the 4 pillars: Encapsulation, Abstraction, Inheritance, Polymorphism).
2. B — private.
3. A — public.
4. B — Abstraction = showing essential features, hiding implementation complexity.
5. B — Abstract class.
6. C — colon `:`.
7. B — instance of a class.
8. B — `Car obj;` (note: `Car obj();` is the famous "most vexing parse" — it's a function declaration, not an object!).
9. B.
10. C — private.
11. B — object creation.
12. C.
13. B.
14. B — compile-time polymorphism.
15. B — 1 (empty classes get 1 byte so every object has a unique address).

### Section B
16. B.
17. C — constructors cannot be static.
18. B.
19. B.
20. B — friendship is not mutual/symmetric.
21. C.
22. B.
23. B — left operand of `<<` is `ostream`, so member overload is impossible; must be free/friend function.
24. B — stays protected.
25. C — becomes private.
26. B — becomes protected.
27. A.
28. A.
29. B.
30. B — shallow copy.
31. B.
32. B.
33. B.
34. B.
35. B.
36. A.
37. B.
38. B — base first, then derived.
39. B — reverse: derived first, then base.
40. B — name hiding.

### Section C
41. B.
42. B.
43. B — calls Base's own version (no dynamic dispatch to Derived yet).
44. B.
45. B.
46. B — virtual inheritance.
47. B.
48. B.
49. B.
50. B.
51. B — THIS IS ONE OF THE MOST COMMONLY TESTED TRAPS. Default args are bound statically.
52. B.
53. B.
54. A.
55. A.
56. B.
57. B.
58. B.
59. B.
60. B — `std::move` is just a cast, it doesn't move by itself.
61. B.
62. B.
63. B.
64. B.
65. B.

### Section D (Twisted/Output-Prediction)
66. B — "Base" prints. Virtual call inside base constructor resolves to Base's own version.
67. C — "A::show 10". Virtual dispatch picks the FUNCTION BODY dynamically (Derived::show runs), but default ARGUMENT VALUES are bound statically to the pointer's declared type (A*), so x=10. Output is actually "B's body but with x=10" → in this exact code it prints `A::show` text only if you literally call `A::show` — re-check: since `show()` is overridden, B::show's body executes ("B::show " printed) but x uses A's default (10). So correct output text is **"B::show 10"** → answer is B, not C. (See note below.)
68. B — "Animal speaks", because `speak()` is not virtual, so it's resolved statically based on pointer type `Animal*`.
69. B — technically undefined behavior, but in practice with most compilers only "Base destroyed" prints, and Derived's memory/resources leak — this is exactly why virtual destructors matter.
70. B.
71. B — object slicing.
72. B — legal, this is how the Template Method pattern works.
73. C — 3.
74. B.
75. C — "A B ~A ~B" is wrong order; correct is construction A→B, destruction reverse B→A, i.e., "A B ~B ~A" → answer B.
76. B — name hiding forces conversion to double.
77. B — "ABC": base class constructors run in the order they're inherited (A then B), then C's own body.
78. B.
79. B.
80. B — slicing again, area() resolves to Shape::area().
81. B — covariant return type.
82. B.
83. A.
84. B — "1 2 1": through Base*, non-virtual data member x resolves to Base::x (1). Through Derived object directly, d.x is Derived::x (2). d.Base::x explicitly accesses Base's x (1).
85. A.
86. B.
87. B.
88. B.
89. B.
90. B — const-qualification mismatch means NO override happens; it's silently a separate function, and virtual dispatch still calls Base's `func() const`.

**Note on Q67:** This question combines two rules at once — (1) which function BODY runs is decided dynamically (virtual dispatch → B's body runs), and (2) which DEFAULT ARGUMENT VALUE is used is decided statically based on the pointer's compile-time type (A* → uses A's default, 10). So the true output is **"B::show 10"**. Treat this as the single most important trap in this whole document — interviewers love it because most people confidently answer either "A::show 10" or "B::show 20," both wrong.

### Section E (True/False)
91. False — destructors cannot be overloaded (no name, no parameters allowed).
92. False — private members of base are never directly accessible in derived, regardless of inheritance type.
93. False — friend functions are not members, so "virtual" is meaningless for them.
94. False — C++ member functions are non-virtual by default; you must opt in with `virtual`.
95. True — pure virtual functions CAN have a definition, callable via `Base::func()`.
96. False — static functions have no `this`, cannot access non-static members without an object.
97. True.
98. True.
99. True.
100. False — return type alone can NEVER differentiate overloads in C++; this causes a compile error.
101. True — access level of an override can be changed freely (though it's poor practice); the base class interface is still used for dispatch through a base pointer.
102. True — technically UB, but in practice this often "works" if the function body never dereferences `this`. Don't rely on it, but interviewers ask this to test depth.
103. True — constructors can never be virtual; destructors not only CAN be virtual, they usually SHOULD be in polymorphic base classes.
104. True.
105. True — even without virtual inheritance, explicit scope resolution (`obj.Base1::x`) disambiguates diamond members; virtual inheritance is only needed if you want a SINGLE shared copy instead of two separate ones.

---

## Quick Revision Cheat-Sheet (memorize these traps — they get recycled across companies)

1. Virtual function called in constructor/destructor → uses the CURRENT class's own version, never a more-derived override.
2. Default arguments on virtual functions → resolved by STATIC type, function body resolved by DYNAMIC type.
3. No virtual destructor + `delete` via base pointer → derived destructor skipped → resource leak (UB).
4. Overload in derived class hides ALL base overloads of that name (name hiding) unless `using Base::func;`.
5. Data members are NEVER polymorphic — only member functions can be virtual.
6. Passing/returning polymorphic objects BY VALUE → object slicing. Always use pointer/reference for polymorphism.
7. Return type alone can't overload a function.
8. `explicit` blocks implicit single-argument constructor conversions.
9. Copy constructor: `Type a = b;` (init). Copy assignment: `a = b;` where `a` already exists.
10. Constructor init list runs in DECLARATION order (base first, then members top-to-bottom as declared in the class), not in the order written in the list.
11. Constructor call order: Base → Derived. Destructor call order: Derived → Base (always reverse).
12. `const` mismatch between base and derived function signatures = NOT an override, just an unrelated overload — silently breaks polymorphism.
13. Private inheritance makes even public base members private in the derived class's public interface.
14. Multiple inheritance diamond → duplicate base subobjects unless the common base is inherited `virtual`.
15. Constructors are never inherited automatically (pre-C++11); use `using Base::Base;` to opt in.

Good luck — you're ready to have OOPs twisted at you from every angle.
