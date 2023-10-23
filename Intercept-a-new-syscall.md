# Implement a new system call handler
For each new system call implemented in CAPIO, unless the 
behaviour is the same of a previously added system call, a new file should be added. The handler must have 
the following signature: 

```
int(*)(long, long, long, long, long, long, long*,long)
```
The meaning of the parameters depends on the syscall that is being intercepted.

# Register a new CAPIO posix handler
To be able to capture the newly implemented syscall, two things have to be done:
* Add the newly created file as an include into `src/posix/handlers.hpp`
* In the file `src/posix/capio_posix.cpp`, in the function `build_syscall_table()`, add a new entry to the `_syscallTable`
* array. The index of the array should be the number of the syscall that is going to be intercepted. This means that it can be the SYS_sysname identifier defined in syscall.h


> [!WARNING]  
> When implementing a new handler, systemcalls should not be used, and if no other option is available, syscalls should be invoked with `syscall_no_intercept()` instead of the default, alreasy implemented, method (this is to avoid to intercept a syscall while already handling one)