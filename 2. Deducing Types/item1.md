# Item 1 - Understand Template type deduction


It's important to understand that **auto**, which is one form of type deduction builds upon **templates** which is the original type deduction mechaninsm introduced in C++98.

The *pseudocode* below represents how we can think funtion templates are **represented**.

```cpp
// Function template representatiom
template<typename T>
void f(ParamType param);

// Call of a templated function
f(expr);
```

During compilation the compiler uses expr to deduce **two** types. One for *T* and one for *ParamType*. These types are **frequently** different, becauese *ParamType* often contains adornments like *const* or reference qualifiers.

For example, if the **template** is declared and called like this:

```cpp
// declared like this
template<typename T>
void f(const T& param);

// called like this
int x = 0;
f(x); 
```

Then *T* is deduced as *int* and *ParamType* deduced as *const int&*.

This is **important**. It is natural to expect that the type deduced for *T* is the same as the type of argument passed to the function i.e *T* is the type of **expr**. But that is not always the case.

The type deducted for *T* is not only dependent on the type of **expr** but also on the type of **ParamType**.

So in other words *T* is dependant on the **type** of the expression passed to the function, but also dependent on **how** the **parameter** in the **function signature is declared**.

**There are three cases of type deduction**
1. *ParamType* is a **pointer** or **reference type**, but not a universal reference.
2. *ParamType* is a universal reference.
3. *ParamType* is neither a pointer nor a reference. 

## Case 1: ParamType is Reference or Pointer but not a Universal Reference

This is the simplest situation where **ParamType** is a **reference** type or a **pointer** type but not a **universal** reference.

Type deduction in this case is:
1. If **expr**'s type is a reference ignore it.
2. Then we **pattern-match expr**'s type agains **ParamType** to determine **T**.

