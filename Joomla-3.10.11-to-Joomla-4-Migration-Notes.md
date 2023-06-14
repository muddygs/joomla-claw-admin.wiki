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


# Install new template
After installing J4 template and **setting as default**, the menu items need updating to point to the new template ID.

1. Go to System > Site Templates Styles
2. Note the ID of the template
3. Update the menu items in the database:  
   ``UPDATE `s1fi8_menu` SET`template_style_id`='11' WHERE template_style_id=22;``  
   where "11" is the new ID and "22" is the old ID
4. Copy any customizations such as .js and .css files