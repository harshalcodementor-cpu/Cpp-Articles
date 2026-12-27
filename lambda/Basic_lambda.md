# C++ Lambda Expressions: C++11 to C++23

General form: `[captures](parameters) -> return_type { body }`

Programs were compiled with GCC 13.3 using `-std=c++23`, except the deducing `this` example, which used GCC 14.

## Index

- [C++11](#c11)
  - [1\. Basic lambda](#1-basic-lambda)
  - [2\. Capture by value and reference](#2-capture-by-value-and-reference)
  - [3\. Mutable lambda](#3-mutable-lambda)
- [C++14](#c14)
  - [4\. Generic lambda](#4-generic-lambda)
  - [5\. Init capture (move capture)](#5-init-capture-move-capture)
- [C++17](#c17)
  - [6\. constexpr lambda](#6-constexpr-lambda)
  - [7\. Capture \*this](#7-capture-this)
- [C++20](#c20)
  - [8\. Template lambda](#8-template-lambda)
  - [9\. Parameter pack in init capture](#9-parameter-pack-in-init-capture)
- [C++23](#c23)
  - [10\. Optional parentheses](#10-optional-parentheses)
  - [11\. Deducing this (recursive lambda)](#11-deducing-this-recursive-lambda)
  - [12\. static lambda](#12-static-lambda)
- [Summary](#summary)

## C++11

### 1. Basic lambda

A lambda is an unnamed function object written where you need it.

```cpp
#include <iostream>

int main() {
    auto add = [](int a, int b) { return a + b; };
    std::cout << add(3, 4) << '\n';
}
```

**Output:**

```text
7
```

### 2. Capture by value and reference

`x` is copied, while `y` refers to the original variable.

```cpp
#include <iostream>

int main() {
    int x = 10, y = 20;
    auto f = [x, &y] { y += x; };
    f();
    std::cout << x << ' ' << y << '\n';
}
```

**Output:**

```text
10 30
```

### 3. Mutable lambda

`mutable` lets the lambda change its own copy. The original `n` stays 0.

```cpp
#include <iostream>

int main() {
    int n = 0;
    auto next = [n]() mutable { return ++n; };
    std::cout << next() << ' ';
    std::cout << next() << ' ';
    std::cout << n << '\n';
}
```

**Output:**

```text
1 2 0
```

## C++14

### 4. Generic lambda

With `auto` parameters, one lambda works with different types.

```cpp
#include <iostream>
#include <string>

int main() {
    auto add = [](auto a, auto b) { return a + b; };
    std::cout << add(1, 2) << '\n';
    std::cout << add(std::string("Hello "), "World") << '\n';
}
```

**Output:**

```text
3
Hello World
```

### 5. Init capture (move capture)

Ownership moves into the lambda, so `p` becomes null (printed as 1).

```cpp
#include <iostream>
#include <memory>
#include <utility>

int main() {
    auto p = std::make_unique<int>(42);
    auto f = [q = std::move(p)] { return *q; };
    std::cout << f() << ' ' << (p == nullptr) << '\n';
}
```

**Output:**

```text
42 1
```

## C++17

### 6. constexpr lambda

The lambda can be evaluated at compile time.

```cpp
#include <iostream>

int main() {
    constexpr auto cube = [](int n) { return n * n * n; };
    static_assert(cube(3) == 27);
    std::cout << cube(3) << '\n';
}
```

**Output:**

```text
27
```

### 7. Capture *this

The whole object is copied, so later changes do not affect the lambda.

```cpp
#include <iostream>

struct Widget {
    int value = 7;
    auto snapshot() { return [*this] { return value; }; }
};

int main() {
    Widget w;
    auto f = w.snapshot();
    w.value = 100;
    std::cout << f() << ' ' << w.value << '\n';
}
```

**Output:**

```text
7 100
```

## C++20

### 8. Template lambda

A named type parameter accepts a `std::vector` of any type.

```cpp
#include <iostream>
#include <vector>

int main() {
    auto first = []<typename T>(const std::vector<T>& v) { return v.front(); };
    std::cout << first(std::vector{9, 8, 7}) << '\n';
}
```

**Output:**

```text
9
```

### 9. Parameter pack in init capture

A whole pack of arguments can be moved into the lambda.

```cpp
#include <iostream>
#include <utility>

template <class... Args>
auto deferredSum(Args... args) {
    return [...xs = std::move(args)] { return (xs + ...); };
}

int main() {
    auto f = deferredSum(1, 2, 3);
    std::cout << f() << '\n';
}
```

**Output:**

```text
6
```

## C++23

### 10. Optional parentheses

Before C++23, `()` was required when using `mutable`.

```cpp
#include <iostream>

int main() {
    auto next = [n = 0] mutable { return ++n; };
    std::cout << next() << ' ';
    std::cout << next() << '\n';
}
```

**Output:**

```text
1 2
```

### 11. Deducing this (recursive lambda)

The lambda receives itself as `self`, so it can call itself.

```cpp
#include <iostream>

int main() {
    auto fib = [](this auto self, int n) -> int {
        return n < 2 ? n : self(n - 1) + self(n - 2);
    };
    std::cout << fib(10) << '\n';
}
```

**Output:**

```text
55
```

### 12. static lambda

A captureless lambda can have a `static` call operator.

```cpp
#include <iostream>

int main() {
    auto mul = [](int a, int b) static { return a * b; };
    std::cout << mul(6, 7) << '\n';
}
```

**Output:**

```text
42
```

## Summary

| Standard | What it added for lambdas (click for example) | Reference |
|---|---|---|
| [C++11](#c11) | [Lambdas](#1-basic-lambda), [captures](#2-capture-by-value-and-reference), [`mutable`](#3-mutable-lambda) | [cppreference](https://en.cppreference.com/w/cpp/language/lambda) |
| [C++14](#c14) | [Generic lambdas](#4-generic-lambda), [init capture](#5-init-capture-move-capture) | [cppreference](https://en.cppreference.com/w/cpp/language/lambda) |
| [C++17](#c17) | [`constexpr` lambdas](#6-constexpr-lambda), [`*this` capture](#7-capture-this) | [cppreference](https://en.cppreference.com/w/cpp/language/lambda) |
| [C++20](#c20) | [Template parameter lists](#8-template-lambda), [pack init capture](#9-parameter-pack-in-init-capture) | [cppreference](https://en.cppreference.com/w/cpp/language/lambda) |
| [C++23](#c23) | [Optional `()`](#10-optional-parentheses), [deducing `this`](#11-deducing-this-recursive-lambda), [`static` lambdas](#12-static-lambda) | [cppreference](https://en.cppreference.com/w/cpp/language/lambda) |
