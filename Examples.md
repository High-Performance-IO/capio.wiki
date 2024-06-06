# CAPIO pipeline examples

In this page, we shall illustrate three different configuration file for three different pipelines.

## noupdate semantic

In this example we have a workflow composed by two applications. The first application writes 5 files and the second application reads these files. The streaming semantics for all the files is "noupdate".

```json
{
  "name": "my_workflow",
  "IO_Graph": [
    {
      "name": "writer",
      "output_stream": [
        "file0.dat",
        "file1.dat",
        "file2.dat",
        "file3.dat",
        "file4.dat",
        "file5.dat"
      ],
      "streaming": [
        {
          "name": ["file0.dat"],
          "committed": "on_close",
          "mode": "noupdate"
        },
        {
          "name": ["file1.dat"],
          "committed": "on_close",
          "mode": "noupdate"
        },
        {
          "name": ["file2.dat"],
          "committed": "on_close",
          "mode": "noupdate"
        },
        {
          "name": ["file3.dat"],
          "committed": "on_close",
          "mode": "noupdate"
        },
        {
          "name": ["file4.dat"],
          "committed": "on_close",
          "mode": "noupdate"
        },
        {
          "name": ["file5.dat"],
          "committed": "on_close",
          "mode": "noupdate"
        }
      ]
    },
    {
      "name": "reader",
      "input_stream": [
        "file0.dat",
        "file1.dat",
        "file2.dat",
        "file3.dat",
        "file4.dat",
        "file5.dat"
      ]
    }
  ]
}


```

## on_close semantics
In this example we have a workflow composed by two applications. The first application writes 5 files and the second application reads these files. The streaming semantics for all the files is on_close.

```json
{
  "name": "my_workflow",
  "IO_Graph": [
    {
      "name": "writer",
      "output_stream": [
        "file0.dat",
        "file1.dat",
        "file2.dat",
        "file3.dat",
        "file4.dat",
        "file5.dat"
      ],
      "streaming": [
        {
          "name": ["file0.dat"],
          "committed": "on_close"
        },
        {
          "name": ["file1.dat"],
          "committed": "on_close"
        },
        {
          "name": ["file2.dat"],
          "committed": "on_close"
        },
        {
          "name": ["file3.dat"],
          "committed": "on_close"
        },
        {
          "name": ["file4.dat"],
          "committed": "on_close"
        },
        {
          "name": ["file5.dat"],
          "committed": "on_close"
        }
      ]
    },
    {
      "name": "reader",
      "input_stream": [
        "file0.dat",
        "file1.dat",
        "file2.dat",
        "file3.dat",
        "file4.dat",
        "file5.dat"
      ]
    }
  ]
}

```


## Mixed semantics

In this example we have a workflow composed by two applications. The first application writes 6 files and the second application reads these files.
The semantics for the following files are:
- the semantic for `file0.dat` is on_close.
- the semantic for `file1.dat` is no_update.
- the semantic for `file2.dat` is not specified. This means that the default on_termination semantics is used.
- the semantic for `file3.dat` is on_termination.
- the semantic for `file4.dat` is no_update. 


If the writer and the reader,  writes and reads the files in order (file0.dat, file1.dat, etc...),  `file2.dat` will interrupt the streaming communication. 
This interruption occurs because the semantics is "on_termination", which mandates that the reader can start reading 'file2.dat' only after the writer has completed the write() operation.

```json

{
  "name": "my_workflow",
  "IO_Graph": [
    {
      "name": "writer",
      "output_stream": [
        "file0.dat",
        "file1.dat",
        "file2.dat",
        "file3.dat",
        "file4.dat",
        "file5.dat"
      ],
      "streaming": [
        {
          "name": ["file0.dat"],
          "committed": "on_close"
        },
        {
          "name": ["file1.dat"],
          "committed": "on_close",
          "mode": "noupdate"
        },
        {
          "name": ["file3.dat"],
          "committed": "on_termination"
        },
        {
          "name": ["file4.dat"],
          "committed": "on_close",
          "mode": "noupdate"
        },
        {
          "name": ["file5.dat"],
          "committed": "on_close",
          "mode": "noupdate"
        }
      ]
    },
    {
      "name": "reader",
      "input_stream": [
        "file0.dat",
        "file1.dat",
        "file2.dat",
        "file3.dat",
        "file4.dat",
        "file5.dat"
      ]
    }
  ]
}

```










