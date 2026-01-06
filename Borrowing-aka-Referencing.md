# Borrowing

Creating a pointer referring to the actual variable

```mermaid
graph LR;
a>pointer] --> b[variable] --> c[("apple")];
```

```rust
fn main() {
    let x = String::from("apple");
    let mut y = &x;       // y is an immutable reference to the reference x
    let z = &mut y;       // z is a mutable reference to y (&(&mut String))

    println!("{}", z);    // OK: First use of z 
    
    println!("{}", y);    // OK: Using y after it was released by z

    println!("{}", z);    // ERROR: Use after invalidation
}
```