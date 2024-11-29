A process is an independent program that runs in its own memory space, with all the resources it needs, such as memory and file handles. A process can contain one or more threads.

* Single-threaded process: A process with one thread of execution.
* Multi-threaded process: A process that can run multiple threads simultaneously (or in an interleaved fashion if there’s only one core, with context switching).

Thread Lifecycle
A thread goes through several stages during its life cycle:

1. New: The thread is created but hasn't started yet.
1. Ready: The thread is ready to be executed but waiting for CPU time.
1. Running: The thread is currently being executed by the CPU.
1. Blocked/Waiting: The thread is waiting for some external event (e.g., I/O operation).
1. Terminated: The thread has completed its task and is no longer running.

In C++, threads can be implemented using **C++ Standard Library threads** (since C++11), and **POSIX Threads (pthread)** is a threading model used in UNIX-like operating systems (Linux, macOS, etc.). Both are used for creating and managing threads, but they differ in their APIs, capabilities, and how they are integrated into the system.

### C++ Threads (std::thread)
std::thread is the thread class that represents a single thread in C++. To start a thread we simply need to create a new thread object and pass the executing code to be called (i.e, a callable object) into the constructor of the object. A callable can be any of the five:

1. A Function Pointer
1. A Lambda Expression
1. A Function Object
1. Non-Static Member Function
1. Static Member Function

To create a thread, you simply instantiate a std::thread object and pass the function to be executed by the thread:

        #include <iostream>
	#include <thread>

	void hello() {
		std::cout << "Hello from thread!" << std::endl;
	}

	int main() {
		std::thread t(hello);  // Create and start the thread
		t.join();              // Wait for thread to finish
		return 0;
	}

i) Launching Thread Using Function Pointer

	void foo(param)
	{ 
	  Statements; 
	}
	// The parameters to the function are put after the comma
	std::thread thread_obj(foo, params);

ii) Launching Thread Using Lambda Expression

	// Define a lambda expression
	auto f = [](params)
	{
		Statements;
	};

	// Pass f and its parameters to thread
	// object constructor as
	std::thread thread_object(f, params);
	
iii) Launching Thread Using Function Objects

	// Define the class of function object
	class fn_object_class {
		// Overload () operator
		void operator()(params)
		{ 
		  Statements; 
		}
	}

	// Create thread object
	std::thread thread_object(fn_object_class(), params)

iv) Launching Thread Using Non-Static Member Function

	// defining class
	class Base {
	public:
		// non-static member function
		void foo(param) { Statements; }
	}

	// object of Base Class
	Base b;

	// first parameter is the reference to the functionn
	// and second paramter is reference of the object
	// at last we have arguments
	std::thread thread_obj(&Base::foo, &b, params);
	
v) Launching Thread Using Static Member Function

	// defining class
	class Base {
	public:
		// static member function
		static void foo(param) { Statements; }
	}

	// object of Base Class
	Base b;
	// first parameter is the reference to the function
	// and rest are arguments
	std::thread thread_obj(&Base::foo, params);
  
### POSIX Threads (pthread)
In pthreads, you use the pthread_create function to create a thread. This function takes several parameters, including a thread identifier, attributes, the function to execute, and its arguments:

	#include <pthread.h>
	#include <iostream>

	void* hello(void* arg) {
		std::cout << "Hello from thread!" << std::endl;
		return nullptr;
	}

	int main() {
		pthread_t thread;
		pthread_create(&thread, nullptr, hello, nullptr);  // Create and start the thread
		pthread_join(thread, nullptr);                       // Wait for thread to finish
		return 0;
	}


1. pthread_create() takes 4 arguments.
1. The first argument is a pointer to thread_id which is set by this function. 
1. The second argument specifies attributes. If the value is NULL, then default attributes shall be used. 
1. The third argument is name of function to be executed for the thread to be created. 
1. The fourth argument is used to pass arguments to the function, myThreadFun. 
1. The pthread_join() function for threads is the equivalent of wait() for processes. A call to pthread_join blocks the calling thread until the thread with identifier equal to the first argument terminates. 
1. all threads share data segment. Global and static variables are stored in data segment. Therefore, they are shared by all threads. Accessing a global variable in a thread is generally a bad idea. In practice, if it is required to access global variable by multiple threads, then they should be accessed using a mutex.

CPP Threads vs Pthreads

![image](https://github.com/user-attachments/assets/efd53349-a11e-4970-9147-4d5b5dfc9c0e)

Ref:
1) https://www.geeksforgeeks.org/multithreading-in-cpp/
2) http://www.csc.villanova.edu/~mdamian/threads/posixthreads.html
