> The global `image` object is used to create image descriptor tables that are used in prototypes defined by the [style API](style API).

The following types of image are currently supported:

* [`image.none`](image.none) - no image
* [`image.composite`](image.composite) - composition images
* [`image.monolith`](image.monolith) - monolith images

Planned for future releases:

* `image.sprite`
* `image.basic` - the images that don't define a `type`
* any others?