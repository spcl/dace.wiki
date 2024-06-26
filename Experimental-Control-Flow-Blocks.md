# Background
SDFGs have long been able to express complex control flow through the use of state machines that wrap dataflow. Even having control flow within dataflow is possible through the use of nested SDFGs.

However, increasingly large programs also lead to a lot of complex control flow. With DaCe's main goal of analyzing and optimizing the _dataflow_, this level of control flow can make analysis and optimization unnecessarily difficult.

# Experimental Control Flow Regions and Blocks
To address this, DaCe 0.15 introduced a new and experimental concept of [nested `ControlFlowRegion`s](https://github.com/spcl/dace/pull/1404). Here, the idea is that groups of nodes and edges in a control flow graph can be bundled together into a region, which can be nested into a different control flow graph where it is expressed as a single node. The main goal of this is to simplify control flow graph analysis passes.

In DaCe 0.15.1, this concept was extended to a special type of `ControlFlowRegion`, a [`LoopRegion`](https://github.com/spcl/dace/pull/1407), which is a control flow region with additional semantics that allow it to represent a control flow loop with a single element. These loop regions are documented [here](https://spcldace.readthedocs.io/en/latest/source/dace.sdfg.html#dace.sdfg.state.LoopRegion), and an example use case expressing a naive 2D matrix-matrix multiplication with 3 nested for-loops can be seen below:

![](https://private-user-images.githubusercontent.com/9193712/280268865-9955e3f4-3356-4c52-b715-323330a0e4e4.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTkzOTA3NjIsIm5iZiI6MTcxOTM5MDQ2MiwicGF0aCI6Ii85MTkzNzEyLzI4MDI2ODg2NS05OTU1ZTNmNC0zMzU2LTRjNTItYjcxNS0zMjMzMzBhMGU0ZTQucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDYyNiUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDA2MjZUMDgyNzQyWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9ZTkwOTYxZjA3NzkyYzJhY2UxMzQxZGJkMjQ0MWI3NjczZDhhNDQ1ZWIzMzhmZjA5NWFjZWI5MDNkMjAyZjdlOCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.wPwk8TUwQ_wOShqT4Ue5vAV3flhV_F6dsarA2zQkNcQ)

## Using Experimental Control Flow Regions in Python / Fortran
From DaCe > 0.16.1 onwards, these loop regions can be automatically generated from the Python and Fortran frontends when a program is annotated with a special `use_experimental_cfg_blocks` flag. An example can be seen below:

```Python
import dace
import numpy

N = dace.symbol('N')

@dace.program(use_experimental_cfg_blocks=True):
def mat_mult(A: dace.float64[N, N], B: dace.float64[N, N]):
    return A @ B

# OR:
mat_mult.use_experimental_cfg_blocks = True
sdfg = mat_mult.to_sdfg()
```

If this flag is set to false or lacking entirely, control flow regions are inlined in the frontend and the generated SDFG contains a single-level, traditional state machine, which is a graph with the only node type being `SDFGState`s. 

If the flag is set, the generated SDFG represents a graph where edges are `InterstateEdge`s, as usual, but nodes are of a general type `ControlFlowBlock`. Each `ControlFlowBlock` can be an `SDFGState`, which represents a basic block in the dataflow context, a special control flow instruction such as a `ContinueBlock`, `BreakBlock`, or `ReturnBlock`, or can itself represent an entire other `ControlFlowRegion`, as is the case with a `LoopRegion`.

## Pass / Transformation Compatibility
This of course represents a significant change in the structure of an SDFG, and many passes and transformations need to adapt a different way of handling an SDFG as a result of this.

To help with backwards compatibility, our pattern matching infrastructure and most pipelines (such as `SDFG.simplify()`) by default assume a pass or transformation is _incompatible_ with this new, hierarchical control flow representation, and will not apply it or check applicability with its `can_be_applied` method, in the case of transformations. Instead, a warning is generated, indicating that compatibility is not given and the pass or transformation was thus skipped. SDFGs are similarly annotated with a property `using_experimental_blocks` if they contain such hierarchical control flow. If this hierarchical control flow is first inlined, `using_experimental_blocks` can be set to False and incompatible transformations may be applied.

### Compatible Passes and Transformations
To indicate to our infrastructure that a pass or transformation has been adapted, the `@dace.transformation.experimental_cfg_block_compatible` decorator can be placed on top of a pass or transformation. If annotated with this decorator, pattern matching and pipelines recognize compatibility and will apply transformations and passes accordingly.

### Incompatible Passes and Transformations
To ensure further robustness, _known_ incompatible transformations can be decorated with the `@dace.transformation.transformation.single_level_sdfg_only` decorator, which wraps _all_ of their external API methods in safety checks that only apply these methods if an SDFG without experimental CFG blocks is given and prints warnings otherwise.

Note that this decorator is optional to provide added safety. In most cases, the absence of any decorator and thus inaction will not cause issues even when using experimental Control Flow Blocks.