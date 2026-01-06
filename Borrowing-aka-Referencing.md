# Borrowing

Creating a pointer referring to the actual variable

Legend
```mermaid
graph LR;
x([variable]) --> y[("value")];
a[mutable reference] -- Exclusive Borrow --> x;
b[[immutable reference]] -- Shared Borrow --> x;
```

## Mutable Reference

```mermaid
graph LR;
var1([x])-->heap[("hello")];
var2[y] -- Exclusive Borrow --> var1;
var3[z] -- Exclusive Borrow --> var2;
```
- using y after z will create a race condition, we can only after z is done with it.

```rust
fn main() {
    let x = String::from("hello");
    let mut y = &x;       // y is an immutable reference to the reference x
    let z = &mut y;       // z is a mutable reference to y (&(&mut String))

    println!("{}", z);    // OK: First use of z 
    
    println!("{}", y);    // OK: Using y after it was released by z

    println!("{}", z);    // ERROR: Use after invalidation
}
```

## Mutable and Immutable Reference

```mermaid
graph LR;
var1([x])-->heap[("hello")]
var2[[y]]-- Shared Borrow --> var1;
var3[z]-- Exclusive Borrow -->var1;
```
- we can't use y after z declaration, as any modification by z will create inconsistency with data


```rust
fn invalid() {
    let mut x = String::from("hello");
    let z = &mut x;
    let y = &x; // throws error as z is modifying x
    println!("{}", z);
    println!("{}", y);
    println!("{}", x);
}
```

```mermaid
graph LR;
var1([x])-->heap[("hello")]
var3[z]-- Exclusive Borrow -->var1;
var2[[y]]-- Shared Borrow --> var3;
```
- acceptable as y is referring after any potential changes that can be made by z to x

```rust
fn valid() {
    let mut x = String::from("hello");
    let z = &mut x;
    let y = &z; // acceptable as follows NLL (Non Lexical Lifetimes)
    println!("{}", z);
    println!("{}", y);
    println!("{}", x);
}
```