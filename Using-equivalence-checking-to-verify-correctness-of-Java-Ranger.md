We've been implementing a technique called [veritesting](https://users.ece.cmu.edu/~aavgerin/papers/veritesting-icse-2014.pdf) for the [Symbolic Pathfinder](https://github.com/SymbolicPathFinder/jpf-symbc) symbolic execution engine. We've implemented veritesting by
1. constructing static summaries of multi-path regions 
2. when SPF runs into a previously-summarized region, it will instantiate and use the region summary instead of executing the multi-path region. 

But how can we verify that a summary is equivalent to the multi-path region that it substitutes ? This is an important question because, if a summary contains semantics different from the multi-path region that it substitutes, SPF will symbolically execute a program that is different from the subject program. We attempt to answer this question by checking if the summary is equivalent to the multi-path region. 

## Technique
Our equivalence-checking uses a test harness that looks like this:
```Java
    void testHarness(TestRegionBaseClass v,
                     int in0) {
        int outSPF = SPFWrapper(v, in0);
        int outJR = JRWrapper(v, in0);
        checkEquality(v, outSPF, outJR);
    }
```


## How can I write a equivalence-check for a region ?

## Related Work
Our test harness is a simpler implementation of the one presented by [Ramos et al.](https://dl.acm.org/citation.cfm?id=2032360) We've assumed that all side-effects of the region can be captured in the return values of the `SPFWrapper` and `JRWrapper` functions. This simplification saves us the engineering effort of implementing a snapshot-restore mechanism in our test harness. Simultaneously, it allows us to construct a set of regression test cases that contain simple but useful regions. 