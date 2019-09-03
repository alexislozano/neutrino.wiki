# Preamble

In the previous part, we created a Window with an "Hello World !" text. It is very nice but we cannot do anything really. In order to add data and work with it in our application, let's use the MCV pattern contained into neutrino.

# What is MVC ?

MVC stands for Model-View-Controller. In this application pattern, a Model contains data which is updated by the Controller and displayed by the View. Here is a diagram taken from Wikipedia :

![MVC](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a0/MVC-Process.svg/218px-MVC-Process.svg.png)

In neutrino, Controllers are called Listener because their functions are triggered by Events.

# A simple counter

In order to demonstrate how MVC works in neutrino, let's create a simple application displaying a Button. Each time the user clicks the Button, the label of the Button should be updated to show the numbers of clicks. Let us first create a new project and make a Window with a Button displaying 0. Write the following into your `main.rs` :

```rust
use neutrino::{App, Window};
use neutrino::widgets::button::Button;

fn main() {
    let mut button = Button::new("my_button");
    button.set_text("0");

    let mut window = Window::new();
    window.set_title("MVC");
    window.set_size(320, 240);
    window.set_child(Box::new(button));

    App::run(window);
}
```

Here is the result we get :

![MVC](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a0/MVC-Process.svg/218px-MVC-Process.svg.png)