# Rust Ownership model
* Rust deals with memory management in a unique way.
* It does not use a garbage collector, but it gives memory safety by few compile time twigs.
* It uses concept of ownership.
* These are the rules of ownership:
   * Each value in a rust has a owner.
   * Only one owner can exist at a time.
   * When owner is out of scope, value is dropped.

You can obtain only a single mutable reference (&mut T) into a given value at any time, and no immutable reference into this value may exist at the same time

You can obtain multiple immutable references (&T) into a given value at any time. However you cannot mutate anything through those references (*).

