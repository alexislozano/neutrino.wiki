# Preamble

In the previous part, we learned to create a very simple application. It is time now to create something a bit more complex. And what better than creating an image viewer app ? Our app will display a centered image. Previous and next buttons will be added at each side of the image. We will then add a menu bar to add some functions and keyboard shortcuts. Let's go !

# Display an image

First we want to display an image. For that, we will use this folder of images. Unzip this folder and put it wherever you want on your disk. We will hardcode the paths in our application, you could use [nfd-rs](https://github.com/saurvs/nfd-rs) if you want the user to choose their image folder.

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

# Add the previous and next buttons

# Add the menu bar