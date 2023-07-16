This is an outline of the process I'm using to migrate from Joomla 3.10.11 to Joomla 4.3.x. Under this plan, the origin for the upgrade to J4 is a fresh install of J3. Later, extensions that will be carried over to J4 are handled.

I'm assuming the reader knows how to manipulate the database (if not, this probably isn't for you!).

**NOTE: Merge `configuration.php`, especially `$secret` (password salt value) from prior J3 site to fresh install.**

# Tables to extract from J3 site

Download the following tables from the J3 site:

* #__categories
* #__content
* #__content_frontpage
* #__menu
* #__menu_types
* #__usergroups
* #__users
* #__user_usergroup_map
* #__redirect_links
* #__viewlevels

# Record module positions

# Handling direct copy of above tables into J4

The J4 admin engine does a pretty good job of recognizing table problems, but not everything is fully handled. Once the tables from J3 are copied to J4, use the admin interface to correct table problems (System -> Database).

## Fixing menu styles

After installing J4 front-end template and **setting as default**, the menu items need updating to point to the new template ID.

1. Go to System > Site Templates Styles
2. Note the ID of the template
3. Update the menu items in the database:  
   ``UPDATE `s1fi8_menu` SET`template_style_id`='11' WHERE template_style_id=22;``  
   where "11" is the new ID and "22" is the old ID
4. Copy any customizations such as .js and .css files

## Fix `com_content` column definitions

* `com_content` column `checked_out` must be nullable (change from DEFAULT 0 to DEFAULT NULL)