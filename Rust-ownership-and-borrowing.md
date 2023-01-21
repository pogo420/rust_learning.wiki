# Rust Ownership model
* Rust deals with memory management in a unique way.
* It does not use a garbage collector, but it gives memory safety by few compile time twigs.
* It uses concept of ownership.
* These are the rules of ownership:
   * Each value in a rust has a owner.
   * Only one owner can exist at a time.
   * When owner is out of scope, value is dropped.
* Stack vs Heap

|Stack | Heap|
|---|---|
|Data structures with _known size_ and _static_ are saved here.| Data structures those are _unknown size_ or _dynamic_ are saved here.| 

* Data types in stack are copied(they have copy trait) while in heap they are moved.
```
let x: u32 = 34;
let y = x; // copied

let s1 = String::from("ola");
let s2=s1; // moved
```
* Passing a variable to a function will move or copy, just as assignment does.
* Sending reference on the other hand more efficient, prevents copying/moving.
* Few rules based on reference:
   * All references are immutable by default.
   * A mutable data can have mutable reference but we need to define explicitly.
   * For a immutable data we cant have mutable reference.
   ```
   let s1: String = String::from("ola");
   let s2: &String = &s1; // valid
   // let s2: &mut String = &s1; // invalid valid

   let s11: mut String = String::from("ola");
   let s21: &String = &s11; // valid
   // let s21: &mut String = &s11; // valid
   ```

   * At any given time, you can have either one mutable reference or any number of immutable references.
      * We can't have mutable and immutable references at same time.
      * We can't have more that one mutable reference of a data.
      * We can have any number of immutable references of a data(Assuming no mutable reference exist at that time).
   * References must always be valid. 
   ```
   fn prevents_dangling() -> &String { // not allowed in rust , dealt during compile time
    let s1 = String::from("aola");
    return &s1; // if allowed it will give a invalid address
   }
   ```

* Master [reference.](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)


