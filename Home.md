Welcome to the special_menu_items wiki!

## Note about the Header block

Please note that menus in a Header Block never have submenus and so it doesn't make sense to use special menu items in that context. For more information and a discussion on that, please review this issue:

 - https://github.com/backdrop-contrib/special_menu_items/issues/21

## Performance Implications

Special Menu Items implements `THEME_link()` to change the rendering of links. For link heavy pages, this may 
result in reduced performance. The `THEME_link()` function can be disabled with a variable in `settings.php`, but 
you will then need to implement the markup changes yourself.

See the notes on the `l()` function and `theme_link()` explanation on [api.backdropcms.org](https://api.backdropcms.org/).

 - https://api.backdropcms.org/api/backdrop/core%21includes%21common.inc/function/l/1
 - https://api.backdropcms.org/api/backdrop/core%21includes%21theme.inc/function/theme_link/1

