# Basic Concepts #

Let's consider simple code snippet (it can be located in single file or spread across multiple files):

```C++

void doSmallJob() {
    sleep(1);
}

void doBigJob() {
    sleep(5);
    for (int kk = 0; kk < 5; ++kk) {
        doSmallJob();
    }
}

void doMainJob() {
    doSmallJob();
    doBigJob();
    doSmallJob();
}

int main() {
    doMainJob();
}

```

Let's look at the execution path (or trace) of this simple program:

```
main() begins

    doMainJob() begins

        doSmallJob() begins
        doSmallJob() ends

        doBigJob() begins
            doSmallJob() begins
            doSmallJob() ends
        doBigJob() endds

        doSmallJob() begins
        doSmallJob() ends

    doMainJob() ends

main() ends
```

Usually we use profiling when we want to optimize time spent by the program
to do some job or to control, that this time does not get to high.
For this we need to answer one or more of the following questions:
* (Simple variant) How much does it take to execute certain region of code?
* As we see from the tracing above program usually execute same regions of
  code repeatedly. So another question may be: 
  * How much time does the program spend in certain region in total including
    including all entry occurances or including only occurances in particular
    context.
  * How many times was certain region executed?
  * What is the average execution time of certain region and normal deviation?



## Zones ##

In das-shiny we call regions of code, which are being measured "zones"
(represented in code by `ShinyZone`). Each zone in our code will have
unique name, so that it can always be uniquely identified.

Often one structures the code with functions, so that natural zones for
profiling are simply functions. But one can consider also different
zones. Important only is that beginning and end of each zone is on the
same level of the trace, as shown above (i.e. if zone contains beginning
of code block (i.e. code between "{" and "}"), then it must contain also
end of this code block. And vice versa: if beginning of zone is contained
in some code block, then end of this zone must also belong to this code
block).

For illustrational purposes let's assume, that we are interested in the
following zones in our program:

```C++

void doSmallJob() {
    // beginning of zone "second_zone"
    sleep(1);
    // end of zone "second_zone"
}

void doMainJob() {
    // beginning of zone "first_zone"
    doSmallJob();
    doBigJob();
    // end of zone "first_zone"
    doSmallJob();
}

int main() {
    doMainJob();
}

```

Defined zones will look in the trace as following:

```
main() begins

    doMainJob() begins

        // beginning of zone "first_zone"

        doSmallJob() begins
        // beginning of zone "second_zone"
        // end of zone "second_zone"
        doSmallJob() ends

        doBigJob() begins
            doSmallJob() begins
            // beginning of zone "second_zone"
            // end of zone "second_zone"
            doSmallJob() ends
        doBigJob() endds

        // end of zone "first_zone"

        doSmallJob() begins
        // beginning of zone "second_zone"
        // end of zone "second_zone"
        doSmallJob() ends

    doMainJob() ends

main() ends
```

It can be seen, that each zone may present in the execution flow
(i.e. in the trace) multiple times.



## Nodes ##

Because each zone can be seen in the trace multiple times, it is clear,
the notion of zone alone is not enough to fully describe the structure
of execution constructs, which we would like to profile.

For this reason notion of "nodes" (and tree of these nodes) is introduced
in das-shiny. Nodes are represented in the code with `ShinyNode`.

Node in das-shiny denotes occurance of zone in execution flow in context
of other zone (or in "null-context" for top level node).

We artificially create root node, which one can associate with the whole
program, i.e. begin of this node is at the beginning of the program and
end of this node is at the end. All other zones and nodes exist in context
of this root node.

```
main() begins
    // node_1 (root) - beginning

    doMainJob() begins

        // beginning of zone "first_zone"
        // node_11 (first_zone) - beginning (in context of node_1)

            doSmallJob() begins
            // beginning of zone "second_zone"
            // node_111 (second_zone) - beginning (in context of node_11)
            // node_111 (second_zone) - end
            // end of zone "second_zone"
            doSmallJob() ends

            doBigJob() begins
                doSmallJob() begins
                // beginning of zone "second_zone"

                // Here we meet zone "zecond_zone" again in context of "node_11",
                // so no new node is created. Instead we are again inside the
                // node "node_111"

                // node_111 (second_zone) - beginning (in context of node_11) - AGAIN!!!
                // node_112 (second_zone) - end - AGAIN!!!

                // end of zone "second_zone"
                doSmallJob() ends
            doBigJob() endds

        // end of node_11
        // end of zone "first_zone"

        doSmallJob() begins
        // beginning of zone "second_zone"
        // node_12 (second_zone) - beginning (in context of node 1)
        // node_12 (second_zone) - end
        // end of zone "second_zone"
        doSmallJob() ends

    doMainJob() ends

    // node_1(root) - end
main() ends
```

One can see, that nodes form a tree with root node as the root of the tree:

```
node_1 (root)
 +- node_11 (first_zone)
 |   +- node_111 (second_zone)
 |
 +- node_12 (second_zone)
```

One can see also, that there is just one node for zone "second_zone" in
the context of node_11 even though second_zone happens two times (even
on different levels of function call tree) in the execution flow in this
context. But both of those occurances are recorded in the same node_11.


...

TODO: Continue


## Shared Zones ##

More precise name for "shared zones" would be "zones, which spann across 
several regions of code.

...

TODO: Complete this section.
