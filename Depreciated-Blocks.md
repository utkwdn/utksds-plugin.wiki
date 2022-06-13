While refactoring the plugin to utilize Wordpress Scripts, we used the opportunity to implement a unified naming convention for all the blocks. The UTK Shared Designed System was renamed the UTK Web Design System, so now all blocks in this plugin are prefixed with `utkwds/`. This caused any pages made with earlier versions of the plugin to break so that all blocks previous created with this plugin throw an unrecoverable error. The Gutenberg Block API's deprecated function can handle any change within a block except for a name change. To give folks who already created a site a path forward with this plugin, there are temporarily two copies each block in the plugin — one a new version with the new name and one an depreciated version with the old name. All the depreciated versions of the blocks include a Transform To function to allow site admins to convert the old versions of blocks on their sites to the new version with only a couple of clicks.

## Converting Blocks

To convert a depreciated block to a new block, select the block in the Gutenberg editor. In the hover over menu for the block, click the block's icon. It will drop a list of blocks the block is capable of being transformed to. Click the non-depreciated version of the block. All the settings and content of the block should carry over with no loss.

## Depreciated Blocks

The depreciated block names are as follows. By the time the plugin is out of beta, they will be removed. Site admins are encouraged to convert their blocks as soon as possible.

* `utksds/accordion`
* `accordion/fold`
* `alert/main`
* `utksds/button`
* `utksds/calendar`
* `card/body`
* `utksds/card`
* `card/footer`
* `card/header`
* `card/heading`
* `card/image`
* `card/main`
* `card/topcap`
* `utksds/column`
* `utksds/columns`
* `utksds/contact`
* `horizontal-rule/main`
* `lead/main`
* `media/content`
* `media-object/main`
* `utksds/overlay`
* `overlay/main`
* `utksds/phone`
* `utksds/phones`
* `utksds/socials`
* `strip/main`
* `tabs/tab`
* `utksds/tabs`