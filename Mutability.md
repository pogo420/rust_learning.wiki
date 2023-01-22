# Mutability 
* By default all data structures in rust are immutable.
* We need to explicitly define a variable mutable.
* A reference is also immutable by default(Reference of immutable variable). We need to explicitly define it as mutable.
* Mutability is a property of borrow `&mut x` or bind `let mut x`.
* Either all the sub fields/data structures are mutable or immutable, their is no hybrid.
* [Reference](https://web.mit.edu/rust-lang_v1.25/arch/amd64_ubuntu1404/share/doc/rust/html/book/first-edition/mutability.html).