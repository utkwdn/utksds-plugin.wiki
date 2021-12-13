The Wordpress button block is extended by two files. The first is located at /src/button/button.js, and the second is plugin.php.

Button.js extends the editor view, adding three new options to the button block. Those are:

* Button Color
* Button Fill Type
* Button Size

As of this writing, button color allows the editor to chose between the default Bootstrap color options — primary, secondary, success, danger, warning, info, light, and dark.

Button fill type give the options for solid, outline, or text (Bootstrap's btn-link class).

Button size has the choices of normal, small, large, and block.

Each option adds a choice class to the button block container div. The list of classes in the container div starts with wp-block-button, and the classes are populated in order of color, fill type, and size.

Addfilter() on plugin.php reads $block_content of the button block. it finds the classes added through the new options by looking for wp-block-button. It breaks them apart into an array called $custom_classes. It compares $custom_classes to a handful of arrays containing the possible options using array_intercept() and stores the results in $btnOptions['fill'], $btnOptions['color'], and $btnOptions['size']. It builds the the Bootstrap class string based on the contents of the $btnOptions array.

Once the Bootstrap class string is assembled, it is inserted into the button's link but looking for the class, wp-block-button__link, and the option classes in the container div are removed to clean up the output HTML.