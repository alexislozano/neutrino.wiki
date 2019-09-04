# Preamble

In the previous part, we learned to create a very simple application. It is time now to create something a bit more complex. And what better than creating an image viewer app ? Our app will display a centered image. Previous and next buttons will be added at each side of the image. We will then add a menu bar to add some functions and keyboard shortcuts. Let's go !

You can see the result of this tutorial by running the command :
```bash
neutrino run --example image_viewer
```

# Display an image

First we want to display an image. For that, we will use [this folder of images](images/image_viewer/Images.zip). Unzip this folder and put it wherever you want on your disk. We will hardcode the paths in our application, you could use [nfd-rs](https://github.com/saurvs/nfd-rs) if you want the user to choose their image folder.

Let us create the base image viewer application with an Image widget, a model, and an Image Listener. We will split the objects in multiple files :
```
main.rs
image_viewer_mod/
    mod.rs
    listeners.rs
    models.rs
```

Let us first create the Model :
```rust
// image_viewer_mod/models.rs

pub struct Images {
    paths: Vec<String>,
    selected: usize,
}

impl Images {
    pub fn new() -> Self {
        Self {
            paths: vec![
                "/home/alexis/Images/autumn.jpg".to_string(),
                "/home/alexis/Images/leaf.jpg".to_string(),
                "/home/alexis/Images/snow.jpg".to_string(),
            ],
            selected: 0,
        }
    }

    pub fn selected_path(&self) -> &str {
        &self.paths[self.selected]
    }

    pub fn next(&mut self) {
        self.selected = if self.selected == 2 {
            0
        } else {
            self.selected + 1
        }
    }

    pub fn previous(&mut self) {
        self.selected = if self.selected == 0 {
            2
        } else {
            self.selected - 1
        }
    }
}
```

Now let's create the listener :
```rust
// image_viewer_mod/listeners.rs

use std::cell::RefCell;
use std::rc::Rc;

use neutrino::widgets::image::{ImageListener, ImageState};
use neutrino::utils::pixmap::Pixmap;

use super::models::Images;

pub struct MyImageListener {
    images: Rc<RefCell<Images>>,
}

impl MyImageListener {
    pub fn new(images: Rc<RefCell<Images>>) -> Self {
        Self { images }
    }
}

impl ImageListener for MyImageListener {
    fn on_update(&self, state: &mut ImageState) {
        let pixmap = Pixmap::from_path(self.images.borrow().selected_path());
        state.set_data(pixmap.data());
        state.set_extension(pixmap.extension());
    }
}
```

We can now update our `mod.rs` file :
```rust
// image_viewer_mod/mod.rs

pub mod listeners;
pub mod models;
```

Finally let's update `main.rs` :
```rust
// main.rs

use std::cell::RefCell;
use std::rc::Rc;

use neutrino::{App, Window};
use neutrino::widgets::image::Image;

mod image_viewer_mod;
use image_viewer_mod::models::Images;
use image_viewer_mod::listeners::MyImageListener;

fn main() {
    let images = Rc::new(RefCell::new(Images::new()));

    let image_listener = MyImageListener::new(Rc::clone(&images));

    let mut image = Image::from_path("my_image", "");
    image.set_keep_ratio_aspect();
    image.set_listener(Box::new(image_listener));

    let mut window = Window::new();
    window.set_title("Image viewer");
    window.set_size(640, 480);
    window.set_child(Box::new(image));

    App::run(window);
}
```

Here is the result :

![](images/image_viewer/1.png)

# Add the previous and next buttons

We have an image viewer able to show only one image. Let's add buttons to change the displayed image. Let us first add two new Listeners :
```rust
// image_viewer_mod/listeners.rs

use std::cell::RefCell;
use std::rc::Rc;

use neutrino::utils::pixmap::Pixmap;
use neutrino::widgets::image::{ImageListener, ImageState};
use neutrino::widgets::button::{ButtonState, ButtonListener};

use super::models::Images;

pub struct MyImageListener {
    images: Rc<RefCell<Images>>,
}

impl MyImageListener {
    pub fn new(images: Rc<RefCell<Images>>) -> Self {
        Self { images }
    }
}

impl ImageListener for MyImageListener {
    fn on_update(&self, state: &mut ImageState) {
        let pixmap = Pixmap::from_path(self.images.borrow().selected_path());
        state.set_data(pixmap.data());
        state.set_extension(pixmap.extension());
    }
}

pub struct MyPrevButtonListener {
    images: Rc<RefCell<Images>>,
}

impl MyPrevButtonListener {
    pub fn new(images: Rc<RefCell<Images>>) -> Self {
        Self { images }
    }
}

impl ButtonListener for MyPrevButtonListener {
    fn on_update(&self, _state: &mut ButtonState) {}

    fn on_change(&self, _state: &ButtonState) {
        self.images.borrow_mut().previous();
    }
}

pub struct MyNextButtonListener {
    images: Rc<RefCell<Images>>,
}

impl MyNextButtonListener {
    pub fn new(images: Rc<RefCell<Images>>) -> Self {
        Self { images }
    }
}

impl ButtonListener for MyNextButtonListener {
    fn on_update(&self, _state: &mut ButtonState) {}

    fn on_change(&self, _state: &ButtonState) {
        self.images.borrow_mut().next();
    }
}
```
On the click on the previous Button, the image will change to the previous one. Same thing for the next Button. Let's now create both Buttons :
```rust
// main.rs

use std::cell::RefCell;
use std::rc::Rc;

use neutrino::{App, Window};
use neutrino::widgets::image::Image;
use neutrino::widgets::button::Button;
use neutrino::widgets::container::{Container, Direction};
use neutrino::utils::icon::BreezeIcon;

mod image_viewer_mod;
use image_viewer_mod::models::Images;
use image_viewer_mod::listeners::{MyImageListener, MyPrevButtonListener, MyNextButtonListener};

fn main() {
    let images = Rc::new(RefCell::new(Images::new()));

    let image_listener = MyImageListener::new(Rc::clone(&images));

    let mut image = Image::from_path("my_image", "");
    image.set_keep_ratio_aspect();
    image.set_listener(Box::new(image_listener));

    let prev_listener = MyPrevButtonListener::new(Rc::clone(&images));

    let mut button_prev = Button::new("button_prev");
    button_prev.set_icon(Box::new(BreezeIcon::Left));
    button_prev.set_listener(Box::new(prev_listener));

    let next_listener = MyNextButtonListener::new(Rc::clone(&images));

    let mut button_next = Button::new("button_next");
    button_next.set_icon(Box::new(BreezeIcon::Right));
    button_next.set_listener(Box::new(next_listener));

    let mut root = Container::new("root");
    root.set_direction(Direction::Horizontal);
    root.add(Box::new(button_prev));
    root.add(Box::new(image));
    root.add(Box::new(button_next));

    let mut window = Window::new();
    window.set_title("Image viewer");
    window.set_size(640, 480);
    window.set_child(Box::new(root));

    App::run(window);
}
```

Here is the result :

![](images/image_viewer/2.png)

# Add the menu bar

Okay, we have a simple image viewer which let us browse in our images. What we would like to add is a menubar with some items in it. We want to have an item with the title "File". In its dropdown, we would like to display to functions with the title "Previous" and "Next" and the shortcuts "Ctrl+Left" and "Ctrl+Right".

In order to do that let us first create our MenuBarListener :

```rust
// image_viewer_mod/listeners.rs

use std::cell::RefCell;
use std::rc::Rc;

use neutrino::utils::pixmap::Pixmap;
use neutrino::widgets::image::{ImageListener, ImageState};
use neutrino::widgets::button::{ButtonState, ButtonListener};
use neutrino::widgets::menubar::{MenuBarState, MenuBarListener};

use super::models::Images;

pub struct MyImageListener {
    images: Rc<RefCell<Images>>,
}

impl MyImageListener {
    pub fn new(images: Rc<RefCell<Images>>) -> Self {
        Self { images }
    }
}

impl ImageListener for MyImageListener {
    fn on_update(&self, state: &mut ImageState) {
        let pixmap = Pixmap::from_path(self.images.borrow().selected_path());
        state.set_data(pixmap.data());
        state.set_extension(pixmap.extension());
    }
}

pub struct MyPrevButtonListener {
    images: Rc<RefCell<Images>>,
}

impl MyPrevButtonListener {
    pub fn new(images: Rc<RefCell<Images>>) -> Self {
        Self { images }
    }
}

impl ButtonListener for MyPrevButtonListener {
    fn on_update(&self, _state: &mut ButtonState) {}

    fn on_change(&self, _state: &ButtonState) {
        self.images.borrow_mut().previous();
    }
}

pub struct MyNextButtonListener {
    images: Rc<RefCell<Images>>,
}

impl MyNextButtonListener {
    pub fn new(images: Rc<RefCell<Images>>) -> Self {
        Self { images }
    }
}

impl ButtonListener for MyNextButtonListener {
    fn on_update(&self, _state: &mut ButtonState) {}

    fn on_change(&self, _state: &ButtonState) {
        self.images.borrow_mut().next();
    }
}


pub struct MyMenuBarListener {
    images: Rc<RefCell<Images>>,
}

impl MyMenuBarListener {
    pub fn new(images: Rc<RefCell<Images>>) -> Self {
        Self {
            images: images,
        }
    }
}

impl MenuBarListener for MyMenuBarListener {
    fn on_change(&self, state: &MenuBarState) {
        match state.selected_item() {
            None => (),
            Some(_selected_item) => {
                match state.selected_function() {
                    None => (),
                    Some(selected_function) => {
                        if selected_function == 0 {
                            self.images.borrow_mut().previous();
                        } else {
                            self.images.borrow_mut().next();
                        }
                    }
                }
            }
        } 
    }
}
```

And let's change our `main.rs`

```rust
// main.rs

use std::cell::RefCell;
use std::rc::Rc;

use neutrino::{App, Window};
use neutrino::widgets::image::Image;
use neutrino::widgets::button::Button;
use neutrino::widgets::container::{Container, Direction};
use neutrino::utils::icon::BreezeIcon;
use neutrino::widgets::menubar::{MenuBar, MenuItem, MenuFunction};

mod image_viewer_mod;
use image_viewer_mod::models::Images;
use image_viewer_mod::listeners::{MyImageListener, MyPrevButtonListener, MyNextButtonListener, MyMenuBarListener};

fn main() {
    let images = Rc::new(RefCell::new(Images::new()));

    let image_listener = MyImageListener::new(Rc::clone(&images));

    let mut image = Image::from_path("my_image", "");
    image.set_keep_ratio_aspect();
    image.set_listener(Box::new(image_listener));

    let prev_listener = MyPrevButtonListener::new(Rc::clone(&images));

    let mut button_prev = Button::new("button_prev");
    button_prev.set_icon(Box::new(BreezeIcon::Left));
    button_prev.set_listener(Box::new(prev_listener));

    let next_listener = MyNextButtonListener::new(Rc::clone(&images));

    let mut button_next = Button::new("button_next");
    button_next.set_icon(Box::new(BreezeIcon::Right));
    button_next.set_listener(Box::new(next_listener));

    let mut root = Container::new("root");
    root.set_direction(Direction::Horizontal);
    root.add(Box::new(button_prev));
    root.add(Box::new(image));
    root.add(Box::new(button_next));

    let mut prev_function = MenuFunction::new("Previous");
    prev_function.set_shortcut("Ctrl+Left");

    let mut next_function = MenuFunction::new("Next");
    next_function.set_shortcut("Ctrl+Right");

    let mut menuitem = MenuItem::new("File");
    menuitem.add(prev_function);
    menuitem.add(next_function);

    let menubar_listener = MyMenuBarListener::new(Rc::clone(&images));

    let mut menubar = MenuBar::new();
    menubar.add(menuitem);
    menubar.set_listener(Box::new(menubar_listener));

    let mut window = Window::new();
    window.set_title("Image viewer");
    window.set_size(640, 480);
    window.set_child(Box::new(root));
    window.set_menubar(menubar);

    App::run(window);
}
```

Here is the result :

![](images/image_viewer/3.png)

# Add keyboard shortcuts

When creating the MenuBar, we displayed keyboard shortcuts on the functions. Let's implement them ! Keyboard shortcuts should be handled by the Window, so let's create a WindowListener :

```rust
// image_viewer_mod/listeners.rs

use std::cell::RefCell;
use std::rc::Rc;

use neutrino::utils::pixmap::Pixmap;
use neutrino::widgets::image::{ImageListener, ImageState};
use neutrino::widgets::button::{ButtonState, ButtonListener};
use neutrino::widgets::menubar::{MenuBarState, MenuBarListener};
use neutrino::WindowListener;
use neutrino::utils::event::Key;

use super::models::Images;

pub struct MyImageListener {
    images: Rc<RefCell<Images>>,
}

impl MyImageListener {
    pub fn new(images: Rc<RefCell<Images>>) -> Self {
        Self { images }
    }
}

impl ImageListener for MyImageListener {
    fn on_update(&self, state: &mut ImageState) {
        let pixmap = Pixmap::from_path(self.images.borrow().selected_path());
        state.set_data(pixmap.data());
        state.set_extension(pixmap.extension());
    }
}

pub struct MyPrevButtonListener {
    images: Rc<RefCell<Images>>,
}

impl MyPrevButtonListener {
    pub fn new(images: Rc<RefCell<Images>>) -> Self {
        Self { images }
    }
}

impl ButtonListener for MyPrevButtonListener {
    fn on_update(&self, _state: &mut ButtonState) {}

    fn on_change(&self, _state: &ButtonState) {
        self.images.borrow_mut().previous();
    }
}

pub struct MyNextButtonListener {
    images: Rc<RefCell<Images>>,
}

impl MyNextButtonListener {
    pub fn new(images: Rc<RefCell<Images>>) -> Self {
        Self { images }
    }
}

impl ButtonListener for MyNextButtonListener {
    fn on_update(&self, _state: &mut ButtonState) {}

    fn on_change(&self, _state: &ButtonState) {
        self.images.borrow_mut().next();
    }
}


pub struct MyMenuBarListener {
    images: Rc<RefCell<Images>>,
}

impl MyMenuBarListener {
    pub fn new(images: Rc<RefCell<Images>>) -> Self {
        Self {
            images: images,
        }
    }
}

impl MenuBarListener for MyMenuBarListener {
    fn on_change(&self, state: &MenuBarState) {
        match state.selected_item() {
            None => (),
            Some(_selected_item) => {
                match state.selected_function() {
                    None => (),
                    Some(selected_function) => {
                        if selected_function == 0 {
                            self.images.borrow_mut().previous();
                        } else {
                            self.images.borrow_mut().next();
                        }
                    }
                }
            }
        } 
    }
}

pub struct MyWindowListener {
    images: Rc<RefCell<Images>>,
}

impl MyWindowListener {
    pub fn new(images: Rc<RefCell<Images>>) -> Self {
        Self {
            images: images,
        }
    }
}

impl WindowListener for MyWindowListener {
    fn on_key(&self, key: Key) {
        match key {
            Key::Left => self.images.borrow_mut().previous(),
            Key::Right => self.images.borrow_mut().next(),
            _ => (),
        }
    }
}
```

Now let's update `main.rs` in order to create and attach the window listener to to window :

```rust
use std::cell::RefCell;
use std::rc::Rc;

use neutrino::{App, Window};
use neutrino::widgets::image::Image;
use neutrino::widgets::button::Button;
use neutrino::widgets::container::{Container, Direction};
use neutrino::utils::icon::BreezeIcon;
use neutrino::widgets::menubar::{MenuBar, MenuItem, MenuFunction};

mod image_viewer_mod;
use image_viewer_mod::models::Images;
use image_viewer_mod::listeners::{MyImageListener, MyPrevButtonListener, MyNextButtonListener, MyMenuBarListener, MyWindowListener};

fn main() {
    let images = Rc::new(RefCell::new(Images::new()));

    let image_listener = MyImageListener::new(Rc::clone(&images));

    let mut image = Image::from_path("my_image", "");
    image.set_keep_ratio_aspect();
    image.set_listener(Box::new(image_listener));

    let prev_listener = MyPrevButtonListener::new(Rc::clone(&images));

    let mut button_prev = Button::new("button_prev");
    button_prev.set_icon(Box::new(BreezeIcon::Left));
    button_prev.set_listener(Box::new(prev_listener));

    let next_listener = MyNextButtonListener::new(Rc::clone(&images));

    let mut button_next = Button::new("button_next");
    button_next.set_icon(Box::new(BreezeIcon::Right));
    button_next.set_listener(Box::new(next_listener));

    let mut root = Container::new("root");
    root.set_direction(Direction::Horizontal);
    root.add(Box::new(button_prev));
    root.add(Box::new(image));
    root.add(Box::new(button_next));

    let mut prev_function = MenuFunction::new("Previous");
    prev_function.set_shortcut("Ctrl+Left");

    let mut next_function = MenuFunction::new("Next");
    next_function.set_shortcut("Ctrl+Right");

    let mut menuitem = MenuItem::new("File");
    menuitem.add(prev_function);
    menuitem.add(next_function);

    let menubar_listener = MyMenuBarListener::new(Rc::clone(&images));

    let mut menubar = MenuBar::new();
    menubar.add(menuitem);
    menubar.set_listener(Box::new(menubar_listener));

    let window_listener = MyWindowListener::new(Rc::clone(&images));

    let mut window = Window::new();
    window.set_title("Image viewer");
    window.set_size(640, 480);
    window.set_child(Box::new(root));
    window.set_menubar(menubar);
    window.set_listener(Box::new(window_listener));

    App::run(window);
}
```

# Conclusion

You are now very proficient in using the MVC model with neutrino. Cheers ! You may head up to the next part if you want to learn about syling your application a bit more.