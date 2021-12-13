The Wordpress table block is extended by two files. The first is located at /src/table/table.js, and the second is plugin.php.

Table.js extends the editor view, adding several new options. Those are:

* Dark Colors (toggle, default false)
* Table head color (radio select — Light, Normal, Dark)
* Striped rows (toggle, default false)
* Table border (radio select — No Border, Normal Border, Extra Border)
* Hoverable rows (toggle, default false)
* Small table (toggle, default false)
* Responsive table (toggle, default true)

The radio selects add a class representing the selection to the figure container element's classes beginning with wp-block-table. The toggle selections only add a class is to the figure element if they are true.

Plugin.php reads the $block_content looking for wp-block-table in order to find the selections the editor chose. It explodes the classes into an array called $custom_classes. It has a series of three arrays that contain the possible selections, and identifies the editor's choices using array_intercept(). It then builds strings of Bootstrap table classes based on the choices. Classes that belong in the table element are placed there. Classes that go in thead are also placed there. Some Bootstrap classes require a container div around the table. For those, the div is created and the classes placed in it.

The selection classes are removed from the figure element to clean up the output HTML.