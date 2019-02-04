Welcome to the rustywires wiki!

## Differences between G and RustyWires

Programming languages typically have a separation between _values_ and _value places_. In G, all wires represent _values_; wires are bound to values at the output terminals of nodes, and send those values to the inputs of downstream nodes. A value place is anything that can store a value and have its value updated. These include things like shift registers, feedback nodes, local and global variables, controls, In Place Element Structure border nodes, and Data Value References. 

A value place has a lifetime, bounded by specific points when it starts and stops existing:
* Global variables have a lifetime for the entire application.
* Local variables and controls have the same lifetime as their containing VI.
* Initialized shift registers and feedback nodes have lifetimes bounded by the diagram that contains them; uninitialized shift registers and feedback nodes retain their values across VI calls, so their lifetime is similar to that of controls.
* IPES border nodes are bounded by their IPES structure.
* Data Value References have dynamic lifetime.

Values, however, do not have defined lifetimes. This fact has some implications that will be explored further below. (Note that reference wires do refer to objects that _do_ have lifetimes--typically, their lifetime is dynamic if the object can be destroyed by user code. However, the _references themselves_ are values which do not have lifetimes.) Furthermore, values are _immutable_ once they are bound; you can branch a wire and do different things with its value downstream, but this results in binding new values and leaves the original value the same.

In RustyWires, all wires represent value _places_. Their lifetimes start when the place is initially bound by connecting a wire to an output, and end when the place is either consumed or no longer used. Multiple wires can be chained into a single value place with node _passthrough terminals_, which are input and output terminal pairs that represent the same value place, and which represent the node using but not consuming the value. Finally, value places can be mutable; nodes can modify in-place the values contained in value places.

RustyWires uses the same concept of _ownership_ as Rust: all values are owned by exactly one value place. RustyWires uses _move semantics_ for transferring values from one place to another: moving a value out of one place and into another makes the initial place no longer available. (Moving and consuming a value is synonymous.) Branching a wire is the same as shallow-copying a value into new value places; not all data types allow shallow-copying, so the compiler will flag an error for any branched wire whose data type cannot be shallow-copied.

RustyWires uses the same rules for _borrowing_, or taking references, as Rust: references to a value must not outlive the value's owner, and references must be either shared and immutable or mutable and exclusive. That is, you can use a value any number of times in parallel as long as you don't change it, and any changes must be done serially.