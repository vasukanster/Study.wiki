# Smart Pointers
It is designed to help manage the lifecycle of dynamically allocated memory more safely and efficiently. Unlike regular pointers, which require manual management of memory (i.e., explicitly deallocating memory using delete), smart pointers automatically handle memory management through automatic reference counting or destruction when the pointer is no longer needed.

A Smart Pointer is a wrapper class over a pointer with an operator like * and -> overloaded. The objects of the smart pointer class look like normal pointers. But, unlike Normal Pointers, it can deallocate and free destroyed object memory.

Below is an example of a simple smart pointer implementation, mimicking some of the behavior of std::unique_ptr. The custom implementation will:

* Manage a dynamically allocated object.
* Automatically delete the object when it goes out of scope.
* Implement move semantics to transfer ownership.
* Provide basic dereferencing (*) and pointer access (->).

Example C++ implementation of smart pointers:
[custom smart pointer](https://github.com/vasukanster/Study/blob/main/Custom%20Smart%20Pointer)
   
## Types of Smart Pointers in C++
### std::unique_ptr:

Ownership: A unique_ptr represents exclusive ownership of the dynamically allocated object. There can be only one unique_ptr that owns a given object at any time. When the unique_ptr goes out of scope, it automatically deallocates the memory.

Transfer of Ownership: Ownership can be transferred via std::move() to another unique_ptr, but it cannot be copied (i.e., it cannot be shared).

    #include <memory>

    class MyClass {
       public:
           MyClass() { std::cout << "MyClass created\n"; }
           ~MyClass() { std::cout << "MyClass destroyed\n"; }
    };

    int main() {
         std::unique_ptr<MyClass> ptr1 = std::make_unique<MyClass>();
    }

![image](https://github.com/user-attachments/assets/51f618a2-0e88-4b84-82e0-ac9f7d7cf249)

### std::shared_ptr:

Ownership: A shared_ptr allows multiple smart pointers to share ownership of the same object. The object is only destroyed when the last shared_ptr that points to it is destroyed (i.e., when the reference count reaches zero).

Reference Counting: Internally, each shared_ptr maintains a reference count, and when a new shared_ptr is copied, this reference count is incremented. When a shared_ptr is destroyed, the count is decremented. If the count reaches zero, the associated object is automatically deleted.

     #include <memory>

     class MyClass {
         public:
            MyClass() { std::cout << "MyClass created\n"; }
            ~MyClass() { std::cout << "MyClass destroyed\n"; }
      };

      int main() {
            std::shared_ptr<MyClass> ptr1 = std::make_shared<MyClass>();
            {
                 std::shared_ptr<MyClass> ptr2 = ptr1;  // Both ptr1 and ptr2 share ownership
                 std::cout << "Inside the inner block\n";
            }  // ptr2 goes out of scope here, but ptr1 still owns the object
            // The object will be destroyed when ptr1 goes out of scope.
      }

![image](https://github.com/user-attachments/assets/0f359541-b22c-427e-88be-a5e043a77c23)

### std::weak_ptr:

Ownership: A weak_ptr is a special kind of smart pointer that does not affect the reference count of the object. It is used to prevent circular references (which can occur with shared_ptr). A weak_ptr can be used to observe an object managed by shared_ptr without preventing its deletion.

Locking: A weak_ptr can be converted to a shared_ptr (via lock()) if the object is still alive, but if the object has been deleted, the lock() function returns an empty shared_ptr.

     #include <memory>

     class MyClass {
        public:
           MyClass() { std::cout << "MyClass created\n"; }
          ~MyClass() { std::cout << "MyClass destroyed\n"; }
     };

     int main() {
          std::shared_ptr<MyClass> ptr1 = std::make_shared<MyClass>();
          std::weak_ptr<MyClass> weakPtr = ptr1;  // weak_ptr does not affect the reference count
    
          // If the shared_ptr is still valid, we can lock the weak_ptr
          if (auto locked = weakPtr.lock()) {
               std::cout << "Weak pointer is still valid\n";
          }
     }

![image](https://github.com/user-attachments/assets/751a8e2a-2728-46c2-a804-45c1ad2258d4)

When to Use Each Type
* Use std::unique_ptr when you need exclusive ownership of an object and do not want to share the object with other parts of your program.
* Use std::shared_ptr when you want multiple parts of your program to share ownership of an object and you want it to be destroyed when the last owner goes out of scope.
* Use std::weak_ptr when you need to observe or reference an object managed by a shared_ptr, but do not want to extend the object’s lifetime unnecessarily (i.e., to avoid circular references).

# Passing a Function as a Parameter in C++

A function can be passed as a parameter with 3 approaches i.e.

1. Passing as Pointer 
1. Using std::function<>
1. Using Lambdas

## Passing Pointer to a Function

    #include <iostream>
    using namespace std;

    // Function that add two numbers
    int add(int x, int y) { return x + y; }

    // Function that takes a pointer to a function
    int invoke(int x, int y, int (*func)(int, int))
    {
	     return func(x, y);
    }

    // Driver Code
    int main()
    {
	     // Pass pointers to add function as required
	     cout << "Addition of 20 and 10 is ";
	     cout << invoke(20, 10, &add) << '\n';
	     return 0;
    }

## Using std::function<>

    #include <functional>
    #include <iostream>
    using namespace std;

    int add(int x, int y) { return x + y; }

    // Function that accepts an object of type std::function<> as a parameter as well
    int invoke(int x, int y, function<int(int, int)> func)
    {
	     return func(x, y);
    }

    // Driver code
    int main()
    {
	     // Pass the required function as parameter using its name
	     cout << "Addition of 20 and 10 is ";
	     cout << invoke(20, 10, &add) << '\n';

	     return 0;
     }

## Using Lambdas

Lambdas in C++ provide a way to define inline, one-time, anonymous function objects. These lambdas can be defined in a place where it is required to pass a function as an argument.

     #include <functional>
     #include <iostream>
     using namespace std;

     // Function that takes a pointer to a function
     int invoke(int x, int y, function<int(int, int)> func)
     {
	     return func(x, y);
     }

     // Driver Code
     int main()
     {
	     // Perform Addition
	     cout << "Addition of 20 and 10 is ";
	     int k = invoke(20, 10,
				[](int x,
					int y) -> int {
					return x + y;
				});

	     cout << k << '\n';

	     return 0;
     }


Ref:https://www.geeksforgeeks.org/