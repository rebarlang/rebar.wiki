Welcome to the rustywires wiki!

## Comparison between G and RustyWires

G and RustyWires are both graphical dataflow languages, meaning that they represent data flowing through computations with _wires_ connected to _nodes_ on diagrams. Nodes can contain nested diagrams--these are typically called _structures_--and pass data between diagrams with _border nodes_. Data flows downstream from output terminals to input terminals. A node executes when the data on each of its terminals is available, that is, each of the nodes that output that data have executed; this defines a partial _dataflow execution order_ whereby any nodes that are not strictly ordered by dataflow can execute concurrently.

Programming languages typically have ways to represent _values_ and _value places_. In G, all wires represent values; wires are bound to values at the output terminals of nodes, and send those values to the inputs of downstream nodes. A value place is anything that can store a value and have its value updated. These include things like shift registers, feedback nodes, local and global variables, controls, In Place Element Structure border nodes, and Data Value References. 

A value place has a lifetime, bounded by specific points when it starts and stops existing:
* Global variables have a lifetime for the entire application.
* Local variables and controls have the same lifetime as their containing VI.
* Initialized shift registers and feedback nodes have lifetimes bounded by the diagram that contains them; uninitialized shift registers and feedback nodes retain their values across VI calls, so their lifetime is similar to that of controls.
* IPES border nodes are bounded by their IPES structure.
* Data Value References have dynamic lifetime.

Values, however, do not have defined lifetimes. (Note that reference wires do refer to objects that do have lifetimes--typically, their lifetime is dynamic if the object can be destroyed by user code. However, the references themselves are values which do not have lifetimes.) Furthermore, values are _immutable_ once they are bound; you can branch a wire and do different things with its value downstream, but this results in binding new values and leaves the original value the same.

In RustyWires, all wires represent value _places_. Their lifetimes start when the place is initially bound by connecting a wire to an output, and end when the place is either consumed or no longer used. Multiple wires can be chained into a single value place with node _passthrough terminals_, which are input and output terminal pairs that represent the same value place, and which represent the node using but not consuming the value. Finally, value places can be mutable; nodes can modify in-place the values contained in value places.

RustyWires uses the same concept of _ownership_ as Rust: all values are owned by exactly one value place. RustyWires uses _move semantics_ for transferring values from one place to another: moving a value out of one place and into another makes the initial place no longer available. (Moving and consuming a value is synonymous.) Branching a wire is the same as shallow-copying a value into new value places; not all data types allow shallow-copying, so the compiler will flag an error for any branched wire whose data type cannot be shallow-copied. Values that can be deep-copied (for example, arrays) must be copied explicitly.

RustyWires uses the same rules for _borrowing_, or taking references, as Rust: references to a value must not last longer than the value's owner, and references must be either shared and immutable or mutable and exclusive. That is, you can use a value any number of times in parallel as long as you don't change it, and any changes must be done serially.

If the owner of a value ends its lifetime without being consumed, then the value is automatically cleaned up, any resources it was using are freed.

These characteristics--ownership, explicit copying, safe references, automatic cleanup--provide some advantages over G:
* Memory usage is easier to control. In G, the programmer typically does not manage memory; rather, the compiler determines when different wire values can reuse the same memory, and the runtime retains some allocations across VI calls in order to decrease memory allocation overhead. The programmer can provide hints to the compiler to modify certain types of values in place, but the compiler can always fall back to creating copies of values where it cannot determine that it would be safe to re-use a value in parallel. The LabVIEW environment has tools to show where copies and allocations may take place, but these are layered on top of the language, rather than being part of it. 

In RustyWires, value reuse and in-place modification is the natural default, and potentially expensive copies must be made explicit in the program.

## Comparison between Rust and RustyWires

Since Rust is a text-based language and RustyWires is graphical, the similarities between them are mainly by analogy. However, there are some areas where RustyWires's graphical implementation of particular concepts has some advantages.

In Rust, lifetimes are related to lexical scopes, that is, the scopes within which variables are defined. (TODO expand)