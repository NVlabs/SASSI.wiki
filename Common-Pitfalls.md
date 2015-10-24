# Common Pitfalls

This page lists some aspects of SASSI instrumentation that have bitten some users.

1. **Instrumenting after instructions in general requires extra care.**  While SASSI makes it possible to add instrumentation after most instructions, some things are awkward or misleading.  **SASSI does not preserve state across instrumented instructions**. When passing parameters to "after" instrumentation handlers, use caution because the state may have changed.  For instance, consider this example:

      LD R4 [R4+8]

   where we are loading a value from the address in `R4` plus eight, and then placing the value loaded back in `R4`.  SASSI allows you to add instrumentation after memory operations, and furthermore, it allows you to check the address of the memory operation.  In this case, however, the address will be wrong, because the value used to compute the address was clobbered.  As another example, it is possible to pass register information to an "after" instrumentation handler.  You can query which registers are sources and destinations, and you can even inspect their values.  However, the values are those after the instruction has executed.  In the case of the above example, `R4` is both a source and a destination.  If we check to see what the value in `R4` is, it will be the value after the instruction has executed.  A soon-to-be-released version will restrict what is possible in "after" instrumentation to reduce this confusion.