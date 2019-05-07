# Design
* We conflate modules and compilation units. That is, each file `f.p4` is module.

* Files are searched in a standard order -- e.g., according to an environment variable like `$P4PATH` and/or command-line arguments to the `p4c` compiler.

* We still run `cpp` over each file before loading. However, this will be discouraged, and we hope soon become uneccessary.

* We import modules by name in a P4 Program.

    * 
    ```
    import f;
    // can now reference f.x and f.y
    ```

    * 
    ```
    import f as g;
    // can now reference g.x and g.y
    ```

    * 
    ```
    from f import x,y;
    // can now reference x and y
    ```

    * 
    ```
    from f import *;
   // @jafingerhut argues against this.
   // However, this would let us say that the compiler automagically does `from core import *`
   // We could consider making core, and perhaps also one architecture per program, as a special
   // case that behaves like `from core import *`, but still not let the P4 developer write
   // `from foo import *` for any other modules.
   ```

* A few issues to think about:
    - Do we write `import core` ? Or do we just automatically import and open that module?
    - Do we write `import v1model` ?

        1. Could specify architecture on the command-line and automagically import, like `core`?
        ```
        ...
        counter(1024) c;
        ...
        switch( ... ) main;
        ```
        1. Could specify the architecture on the command-line but manually import architecture
        ```
        import psa
        ...
        psa.counter(1024) c;
        ...
        psa.switch( ... ) main;
        ```
        1. Could specify the architecture on the command-line but automagically import with a wildcard
        ```
       from psa import *
       ...
       counter(1024) c;
       ...
       switch( ... ) main;
       ```

       1. Could include using `cpp` directives

        ```
        #include<psa.p4>
        ...
        counter(1024) c;
        ...
        switch( ... ) main;
        ```

* Circular dependencies between compilation units not allowed