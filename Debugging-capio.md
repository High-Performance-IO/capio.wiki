Debug happens in two different ways, depending on the fact that you are debugging the server or the intercepting library. 

## Enable logging
To enable logging, run cmake with `-DCAPIO_LOG=TRUE` as parameters, and then compile. Log messages are not going to be compiled when building without `-DCAPIO_LOG=TRUE`.

## Log levels
Capio uses different log levels. To be more precise, a macro `CAPIO_MAX_LOG_LEVEL` is defined in both `src/posix/libcapio_posix.cpp` and in `src/server/capio_server.cpp`. This is done to allow different log levels on the two components.

`CAPIO_MAX_LOG_LEVEL` can have three different values:
- -1: in this case everything is logged (caution: this level can, and will, generate massive logfiles. Use at your own risk).  
- 0: in this case, this is equal to have `-DCAPIO_MAX_LOG_LEVEL=FALSE` as no logging will occur
- CAPIO_MAX_LOG_LEVEL > 0: in this case, capio will log up to a CAPIO_MAX_LOG_LEVEL re entrant function call.

Logging functionality is implemented in `src/common/capio/logger.hpp`

## Logging on capio_server
CAPIO server will log to the logfile provided at launch. if no log file name was specified, it will log to a default logfile called `server_rank_[].log`. Different server istances, wich are all started with mpirun, will have a different number following the logfile, to distinguish the different process. If you will run two capio_server with different mpirun invocation, logfiles will be mixed.

## Logging on libcapio_posix.so
The shared library will log by printing log messages to stderr. 

## Logging explained.
Every time a function is called, a first call will occur printing the parameters of the call, then some optional log messages might occur, and finally a message that will say when the function returned. 

The log entry has this general form:

`tid[caller_tid] - at[function]: message`

where calelr_tid is the tid of the process that wrote the log entry, and the function is where it was generated.

## Adding log to new functions
First of all, to be able to use logging inside of a function, the first thing to do is to add the following line:

`START_LOG(tid, message, ...);`

where
- tid: should be the tid (if available) of the calling function
- message: is a string that will be formatted
- ...: are the parameters that will be added to the string 

Afer this the `LOG("message", ...);` method is available to be used to print custom log messages.

It is also possible to log error messages, wich will result in fatal termination with `ERR_EXIT(message, ...);`