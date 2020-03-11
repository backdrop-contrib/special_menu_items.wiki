Welcome to the special_menu_items wiki!

## Performance Implications

Special Menu Items implements `THEME_link()` to change the rendering of links. For link heavy pages, this may 
result in reduced performance. The `THEME_link()` function can be disabled with a variable in `settings.php`, but 
you will then need to implement the markup changes yourself.

See the notes on the `l()` function and `theme_link()` explanation on [api.backdropcms.org](https://api.backdropcms.org/).

 - https://api.backdropcms.org/api/backdrop/core%21includes%21common.inc/function/l/1
 - https://api.backdropcms.org/api/backdrop/core%21includes%21theme.inc/function/theme_link/1