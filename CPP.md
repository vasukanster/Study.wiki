## Smart Pointers
It is designed to help manage the lifecycle of dynamically allocated memory more safely and efficiently. Unlike regular pointers, which require manual management of memory (i.e., explicitly deallocating memory using delete), smart pointers automatically handle memory management through automatic reference counting or destruction when the pointer is no longer needed.

A Smart Pointer is a wrapper class over a pointer with an operator like * and -> overloaded. The objects of the smart pointer class look like normal pointers. But, unlike Normal Pointers, it can deallocate and free destroyed object memory.

Below is an example of a simple smart pointer implementation, mimicking some of the behavior of std::unique_ptr. The custom implementation will:

* Manage a dynamically allocated object.
* Automatically delete the object when it goes out of scope.
* Implement move semantics to transfer ownership.
* Provide basic dereferencing (*) and pointer access (->).

Example C++ implementation of smart pointers:
[custom smart pointer](https://github.com/vasukanster/Study/blob/main/Custom%20Smart%20Pointer)
    

