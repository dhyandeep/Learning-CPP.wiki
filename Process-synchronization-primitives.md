
In a multiprocessing / multithreading system, there would be some scenario where multiple processes or threads should execute in a certain sequence for achieving a collective or a interdependent action. This sort of sequenced execution is achieved using Synchronization primitives in operating systems.

Windows operating system mainly provides following synchronization primitives:

*  Mutexes
*  Semaphores
*  Critical Section
*  Condition Variables
*  Events

### Mutexes

Mutexes are sychronization primitives used to make surrounding code atomic.
Why should we make a code atomic?

Consider a scenario where 2 functions calls same functions at the same time. which is using a global variable.
this can cause synchronization issues while accessing the shared global variable.

For avoiding the dependencies, you should write a re-entrant code in theses situations
typical c-standard libraries are non re-entrant(even the default Gnu-c compiler libraries)
we can make a certain block of code re-entrant by adding locking and unlocking an operating system provided 
locking mechanism.

Generally we can use mutexes to implement re-entrant functions. Surronding the shared resource code with mutex lock and unlock can make the code re-entrant.

"A function is said to be reentrant if there is a provision to interrupt the function in the course of execution, service the interrupt service routine and then resume the earlier going on function, without hampering its earlier course of action. Reentrant functions are used in applications like hardware interrupt handling, recursion, etc." - geeksforgeeks

Basic operations that can be performed on a mutex are

1. Lock
2. Unlock

They can only be unlocked by the owned(locked) thread (used for controlling access to a shared resource).
Mutexes will internally contain a binary variable and a queue of waiting tasks on that mutex

    //conceptual implementation
    struct mutex
    {
        bool val;
        TCB* block_queue;
    };
upon allocation of a mutex, 

    var.queue = NULL;//initially no one waiting
    var.val = 1; //initially available

if n tasks tries to aquire the mutex, only first will be succeeded other n-1 task will wait in queue
when that task finishes, one of the other task in the queue starts to executed

### Counting semaphores

a multitasking safe counter that can be incremented and decremented atomically using API functions

conceptual implementation of semaphores
    //similar data structure to mutex
    //differs in uses

    struct semaphore
    {
        int val;
        TCB* block_queue;
    }

ISRs can only make non blocking RTOS calls
its never safe to wait for a semaphore inside an interrupt service routine.
But its ok to signal a semaphore from an ISR
Difference between semaphores and mutexes.
Both semaphores and mutexes can be used cross-process, but there are 2 main difference between them.
1. Semaphores are signalling mechanism whereas mutexes are locking mechanism
2. The order of signalling is not important for semaphores. Whereas, the aquired thread should only release the mutex.

### Condition Variables

A condition variable is generally used to avoid busy waiting (looping repeatedly while checking a condition) while waiting for a resource to become available. For example, if you have a thread (or multiple threads) that can't continue onward until a queue is empty, the busy waiting approach would be to very inefficient.
Condition variables in windows cant be shared across processes, and they have no history like semaphores.

### Events

Event objects are another signalling mechanism which can be used for cross process or cross thread synchronization.
Unlike semaphore signals, it has only 2 states SET/RESET. Windows has two types of event objects namely, auto reset and manual reset events.  Auto reset events resets the event status once a single waiting thread is released. In manual reset Events, We should call ResetEvent function to reset the event after the waiting thread is released.

### Critical sections

Critical sections are very similar to Mutexes expect that they can't be used cross-process in windwos(usage is restricted across threads).
They are faster compared to mutexes. This can be considered if performance of the synchronization mechanism is a concern.
Threads uses EnterCriticalSection and LeaveCriticalSection operations in criticalsection variables instead of lock and unlock for mutex.

