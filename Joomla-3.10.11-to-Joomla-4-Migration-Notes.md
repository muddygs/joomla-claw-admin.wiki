This is an outline of the process I'm using to migrate from Joomla 3.10.11 to Joomla 4.3.x. Under this plan, the origin for the upgrade to J4 is a fresh install of J3. Later, extensions that will be carried over to J4 are handled.

I'm assuming the reader knows how to manipulate the database (if not, this probably isn't for you!).

**NOTE: Merge `configuration.php`, especially `$secret` (password salt value) from prior J3 site to fresh install.**

# Tables to extract from J3 site
* #__categories
* #__content
* #__content_frontpage
* #__menu
* #__menu_types
* #__usergroups
* #__users
* #__user_usergroup_map
* #__redirect_links
