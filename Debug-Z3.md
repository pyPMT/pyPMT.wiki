To get Z3 to output traces:
* Enable your virtual environment 
* Compile Z3 with `python3 scripts/mk_make.py --debug --trace --python` 
* `make install` to substitute the pypi version
* Modify your code. After creating the solver:

```
z3.set_param('trace', True)
z3.set_param('verbose', 10)
# enable traces for various stuff:
z3.enable_trace(X)
z3.enable_trace(Y)
...
```

Look into the Z3 source code for lines like:
`TRACE("bound_propagator_detail", tout << "new upper x" << x << " " << m.to_string(k) << " strict: " << strict << "\n";);`
These are the functions that are traced. `X` and `Y` are the strings at the start of the `TRACE` function call

Some of the useful/mentioned ones are:
* "before_search"
* "after_search"
* "before_simplifier"
* "after_simplifier"
* "asserted_formulas"
* "bv" (and variants found in theory_bv)
* "resolve_conflict"
* "set_conflict"
* "arith" (and variants found in theory_arith*, theory_lra.cpp)
* "rewriter"
* "search"
* "activity_profile* (vsids values, also called "hot bools")
* "decide_detail"
* "ackermannize"
* "pop_scope_detail" (A LOT of info)
* "context"

Most of them useful ones seem to be in `smt_context.cpp`
Those use enode definitions `#n := (f #i_1 ... #i_n)`, where `#i_k` is the root of the k-th argument of the enode #n.
