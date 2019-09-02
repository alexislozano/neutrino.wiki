# Preamble

Let's now create our first Hello World program ! In programming, the Hello World program is usually the first exrecise you do in order to learn a new language or a new framework. As we are using a GUI framework, we are going to display a simple centered label with the text "Hello World !".

# Your first window

In order to display a label in a window, we must first create a window. Let's do this. Create a new Rust binary project and add the neutrino crate in your Cargo.toml. Go to main.rs and write the following code :
```rust
use neutrino::{App, Window};

fn main() {
    let mut window = Window::new();
    window.set_title("Hello World");
    window.set_size(320, 240);

    App::run(window);
}
```

Run your code. You should get something like that :
![](images/Hello-world/1.png)