# Preamble

Neutrino is full of suprise ! You can do other things not written in the first 
parts of this tutorial. Let us dive in some other features.

# Time generated events 

Let say you want to count the seconds elapsed since the launch your application.
You can ! Just use the `set_timer(1000)` function on your Window object :

```rust
// ...

let mut window = Window::new();
window.set_title("Timer");
window.set_size(320, 240);
window.set_child(Box::new(button));
window.set_timer(1000); // period in ms 
window.set_listener(Box::new(wlistener));

App::run(window);

```

Here, a `Tick` event will be emitted every 1000ms = 1s. Look at the result of
the `timer` example :

![](images/more/1.png)

# Side Pane

You can create a Sidepane very easily with Neutrino ! You just have to add tabs
with `Direction::Vertical`. Here is the result on `demo_fluent` :

![](images/more/2.png)