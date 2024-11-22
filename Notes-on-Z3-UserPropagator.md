When throwing conflicts, only the first one survives, the others seem to be ignored. Therefore if we can generate some, keep the smallest one ([link](https://github.com/Z3Prover/z3/discussions/7109))

To produce a lemma (an implied constraint) that can be garbage collected when the solver wants, you can use the `propagate` function with an empty set of premises ([link](https://github.com/Z3Prover/z3/discussions/7087#discussioncomment-8159204))

Frame axioms in planning has been shown to be able to be implemented as a propagator by spliting the frame axioms in one clause per possible action making the change ([link](https://github.com/Z3Prover/z3/discussions/5678)