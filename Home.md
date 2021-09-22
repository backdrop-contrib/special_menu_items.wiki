Welcome to the special_menu_items wiki!

## Note about the Header block

Please note that menus in a Header Block never have dropdown submenus and so it doesn't make sense to use special menu items in that context. For more information and a discussion on that, please review this issue:

 - https://github.com/backdrop-contrib/special_menu_items/issues/21

## Performance Implications

Special Menu Items rewrites `THEME_menu_link()` to change the rendering of the menu links. For menu heavy pages, this may result in reduced performance. 