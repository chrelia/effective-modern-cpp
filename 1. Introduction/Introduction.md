# Introduction


## Key points

1. In concept, **rvalues** usually correspond to temporary objects returned from functions. While **lvalues** correspond to **objects** you can usually refer to by **name**,  or by following a **pointer** or **lvalue reference**.

2. Useful general rule of thumb is, if we want to determine if an **expression** is an **lvalue** is to ask if we can take it's address. If we can take it's address it usually is an **lvalue**, if not it's an **rvalue**.


3. This is **important**. The **type** of an **expression** is independend of whether the **expression** is an **lvalue** or an **rvalue**. Meaning we can have **rvalues** of type T and **lvalues** of type T. Like the example below, the variable **type** is **rvalue refernce type** but the parameter itself is an **lvalue**. In general, all parameters are **lvalues**.


    ```cpp
    class Widget {
    public:
        Widget(Widget&& rhs); // type is rvalue reference, parameter is lvalue
    };
    ```

4. Objects initialized by other objects are considered **copies** of the initializing object, regardless if the object was initialized via the **move** constructor or the **copy** constructor.
    ```cpp

    void someFunc(Widget w);   //someFunc's parameter w is passed by value

    Widget wid;                // wid is some Widget

    someFunc(wid);             // w is a copy of wid that's created via a copy constructor
    
    someFunc(std::move(wid));  // w is a copy of wid that is created via a move constructor
    ```

5. Well designed functions are **exception safe**, meaning they offer at least the basic exception guarantee, a.k.a **basic guarantee**. Meaning it **assures** to the caller no data structures are corrupted and no resources are leaked. The **strong guarantee** assures that the state of the program remains as it was prior to the call.

6. **Function objects** created though lambda functions are known as **closures**. They consist of the code of the lambda function and the environment (captured variables) from the scope where it was defined
    ```cpp
    int x = 10;
    auto closure = [x]() { return x + 5; }; // 'closure' is the closure object   
    ```

7. **Declarations** introduce names and types without giving details on where the storage is located or how things are implemented.

8. **Definitions** provide the storage location or implementation details.

9.  A function's **signature** is the return and parameter types, ommiting the function and parameter names. For example the someFunc signature is void(Widget).
