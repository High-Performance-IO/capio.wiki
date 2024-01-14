
> [!WARNING] 
> This wiki is a WIP... to get direct help [Create a new issue](https://github.com/High-Performance-IO/capio/issues/new)

# Compile capio

```bash
git clone https://github.com/High-Performance-IO/capio.git capio && cd capio
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
```

It is also possible to enable log in CAPIO, by defining `-DCAPIO_LOG=TRUE`.

# Use CAPIO in your code

Good news! You don't need to modify your code to benefit from the features of CAPIO. You have only to do three steps (
the first is optional).

1) Write a configuration file for injecting streaming capabilities to your workflow

2) Launch the CAPIO deamons with MPI passing the (eventual) configuration file as argument on the machines in which you
   want to execute your program (one deamon for each node). If you desire to specify a custom folder
   for capio, set `CAPIO_DIR` as a enviroment variable.
   ```bash
   [CAPIO_DIR=your_capiodir] mpiexec -N 1 --hostfile your_hostfile [build_dir]src/server/capio_server -c conf.json 
   ```

> [!NOTE] 
> if `CAPIO_DIR` is not specified when launching capio_server, it will default to the current working directory of
capio_server.

3) Launch your programs preloading the CAPIO shared library like this:
   ```bash
   CAPIO_DIR=your_capiodir LD_PRELOAD=path/to/src/src/libcapio_posix.so ./your_app args
    ```

> [!WARNING]  
> `CAPIO_DIR` must be specified when launching a program with the CAPIO library. if `CAPIO_DIR` is not specified, CAPIO 
  will not intercept syscalls.