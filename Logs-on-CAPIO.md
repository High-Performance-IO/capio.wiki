Debug happens in two different ways, depending on the fact that you are debugging the server or the intercepting library. 

## Enable logging
To enable logging, run cmake with `-DCAPIO_LOG=TRUE` as parameters, and then compile. Log messages are not going to be compiled when building without `-DCAPIO_LOG=TRUE`.

By default, capio logs to a folder named `capio_logs`. inside that folder, two more folders are created:

- `posix` which contains all the logs for posix applications, grouped inside folders named after the hostname of the machine that generated the logfile
- `server` which contains all the logs for capio servers, grouped inside folders named after the hostname of the machine that generated the logfile.

The name of the master log folder (the one that by default is called `capio_logs` can be changed for both server and posix in the way explained below. The prefix of the log file names can also be changed as described below.

> [!CAUTION]
> CAPIO can, and more importantly WILL, create massive log file. be prepared to see gigabytes of logs generated

> [!CAUTION]
> CAPIO logs will leak the content of the file to the logs. If you need to send US logs, be shure that the data on which your tests are executed, do not contain sensitive information! 

> [!CAUTION]
> Logging capabilities carries overhead when compiled into CAPIO. for production applications, DO NOT COMPILE logging capabilities in capio

## Log levels
Capio uses different log levels. To be more precise, a macro `CAPIO_MAX_LOG_LEVEL` is defined in both `src/posix/libcapio_posix.cpp` and in `src/server/capio_server.cpp`. This is done to allow different log levels on the two components.

`CAPIO_MAX_LOG_LEVEL` can have three different values:
- -1: in this case everything is logged (caution: this level can, and will, generate massive logfiles. Use at your own risk).  
- 0: in this case, this is equal to have `-DCAPIO_MAX_LOG_LEVEL=FALSE` as no logging will occur
- CAPIO_MAX_LOG_LEVEL > 0: in this case, capio will log up to a CAPIO_MAX_LOG_LEVEL re entrant function call.

Logging functionality is implemented in `src/common/capio/logger.hpp`

## Logging on capio_server
CAPIO server will log to the logfile provided at launch. if no log file name was specified, it will log to a default logfile called `server_thread_[].log`. Different server instances will have a different number following the logfile, to distinguish the different process. 
you can also specify the following parameter at launch time:
- `-d` or `--log-dir` will create a folder containing all the server logs
- `l` or `--log` will create the logfiles with the specified prefix

## Logging on libcapio_posix.so
Capio posix uses environment variables to command the logging behavior of capio. you can specify:

-`CAPIO_LOGFILE` which will change the prefix of each log file
- `CAPIO_LOGDIR` which will change the folder name that contains all the logs

## Logging explained.
Every time a function is called, a first call will occur printing the parameters of the call, then some optional log messages might occur, and finally a message that will say when the function returned. 

The log entry has this general form:

`at[function]: message`

where function is where the message was generated.

## Adding log to new functions
First of all, to be able to use logging inside of a function, the first thing to do is to add the following line:

`START_LOG(tid, message, ...);`

where
- tid: should be the tid (if available) of the calling function
- message: is a string that will be formatted
- ...: are the parameters that will be added to the string 

Afer this the `LOG("message", ...);` method is available to be used to print custom log messages.

It is also possible to log error messages, wich will result in fatal termination with `ERR_EXIT(message, ...);`