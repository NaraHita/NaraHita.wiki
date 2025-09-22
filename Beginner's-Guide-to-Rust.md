# Beginner's Reference Guide to Rust Programming

Rust is a modern, fast, and safe systems programming language. It is designed to provide memory safety without a garbage collector and has strong support for concurrency.

---

## What You Need to Get Started

- **Rust toolchain:** Includes the Rust compiler and essential tools.
- **Code editor or IDE:** Visual Studio Code (with Rust extensions), RustRover (JetBrains), or your preferred editor.

To install Rust, visit [rustup.rs](https://rustup.rs) and follow the installation instructions for your operating system.

---

## Creating Your First Rust Project

1. Open a terminal and run:

cargo new hello_rust
cd hello_rust

2. This creates a new project folder with a basic "Hello, world!" program.

3. To run your program, use:

cargo run

You should see the output:
Hello, world!


---

## Basic Rust Syntax

### Main Function

Every Rust program starts with a `main` function:

fn main() {
println!("Hello, world!");
}


### Variables

Variables are immutable by default. Use `mut` to make them mutable:

let x = 5; // immutable
let mut y = 10; // mutable
y = 15;

### Control Flow

Control flow uses `if`, `else`, `for`, and `while`:

if x > 5 {
println!("x is greater than 5");
} else {
println!("x is 5 or less");
}


---

## Using External Libraries (Crates)

Rust uses **Cargo** as package manager. Crates are external libraries you can add in your `Cargo.toml` file:

[dependencies]
chrono = "0.4"


Example using the `chrono` crate to print the current date:

use chrono::Local;

fn main() {
let now = Local::now();
println!("Current date and time: {}", now);
}


---

## Useful Commands

- Build your project: `cargo build`
- Run your project: `cargo run`
- Check formatting: `cargo fmt`
- Run tests: `cargo test`

---

## Recommended Learning Resources

- [The Rust Programming Language Book](https://doc.rust-lang.org/book/)
- [Rust By Example](https://doc.rust-lang.org/rust-by-example/)
- Official Rust website: [rust-lang.org](https://www.rust-lang.org/learn)

---

## Tips for Beginners

- Practice by writing small programs daily.
- Read Rust compiler error messages carefully — they are very helpful.
- Use Cargo to manage dependencies and builds.
- Join the Rust community forums and chat for help and advice.

---

Rust is a powerful language that emphasizes safety, concurrency, and performance. With determination and practice, you can master Rust and build efficient, reliable software.

Happy coding!
