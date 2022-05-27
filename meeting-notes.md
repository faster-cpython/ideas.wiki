> NOTE: we aren't actually using this anymore to record meeting notes.

(top is newest)

## \<DATE> - ...

* ...

## 2021-07-26 - sync meeting

* Eric wrapped up work on running pyston benchmarks with pyperformance
   * will discuss with Victor when available
* Eric posted a flamegraph to issue #25
   * it isn't clear on how to interpret it (yet)
   * the number of samples is probably too low
   * produced in a VM, which probably affects the results (will run on benchmarking machine)
   * results may be better if using a release build
   * use less inlined functions
* Mark is investigating changes to object layout to support better specialization in the shared-keys case (issue #72)
* further discussion of options related to specializing LOAD_ATTR
* considered which other opcodes we should specialize next (binary ops? in-place? reverse?)