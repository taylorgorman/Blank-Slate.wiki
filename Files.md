Files listed in the order they're `require_once`'d. Everything's on one page to make it easier for me, just hit Cmd+F or Ctrl+F to search this page for your desired file.

---

#### [plugins/blank-slate/structure/page.php](plugins/blank-slate/structure/page.php)

- Modifies Page post type.
- Adds excerpt.
- Removes trackbacks, comments, & author.

#### [plugins/blank-slate/structure/roles.php](plugins/blank-slate/structure/roles.php)

- Adds `edit_theme_options` capability to editor role so editors can modify widgets and menus.

#### [plugins/blank-slate/abstract/post-type.php](plugins/blank-slate/abstract/post-type.php)

- Function `bs_register_post_type` to simplify and call `register_post_type` with practical defaults.
- DEPRICATED Class `bs_post_type` to register post type and do a crap ton of other stuff.

#### [plugins/blank-slate/abstract/taxonomy.php](plugins/blank-slate/abstract/taxonomy.php)

- Function `bs_register_taxonomy` to simplify and call `register_taxonomy` with practical defaults.

#### [plugins/blank-slate/abstract/scheduled.php](plugins/blank-slate/abstract/scheduled.php)

- UNFINISHED Adds feature to turn any post type into a scheduled post type.

#### [plugins/blank-slate/functions/get_author_posts_link.php](plugins/blank-slate/functions/get_author_posts_link.php)

- Function `get_author_posts_link` does just that. This should be in WP Core.

#### [plugins/blank-slate/functions/get_post_thumbnail_url.php](plugins/blank-slate/functions/get_post_thumbnail_url.php)

- Function `get_post_thumbnail_url` does just that. Tbh, this should be in WP Core, too.

#### [plugins/blank-slate/functions/highest_ancestor.php](plugins/blank-slate/functions/highest_ancestor.php)

- Function `get_highest_ancestor`.
- Function `highest_ancestor` echoes `get_highest_ancestor`.
- Function `is_highest_ancestor`.

#### [plugins/blank-slate/functions/bs_list_contextually.php](plugins/blank-slate/functions/bs_list_contextually.php)

- Function `bs_list_contextually` is situationally aware and uses `wp_list_categories` and `wp_list_pages`.

#### [plugins/blank-slate/functions/bs_svg_sprite.php](plugins/blank-slate/functions/bs_svg_sprite.php)

- Function `bs_svg_sprite` generates HTML for SVG sprite with use tag.

#### [plugins/blank-slate/functions/bs_nav_menu.php](plugins/blank-slate/functions/bs_nav_menu.php)

- Function `bs_nav_menu` to simplify and call `wp_nav_menu` with practical defaults. Also strips `<ul>` and `<li>` tags.
- Function `lia2a` removes `<li>` tags, moving attributes to child `<a>`. Used by `bs_nav_menu`.

#### [plugins/blank-slate/functions/bs_paginate_links.php](plugins/blank-slate/functions/bs_paginate_links.php)

- Function `bs_paginate_links` to simplify and call `paginate_links` with practical defaults.

#### [plugins/blank-slate/admin/general.php](plugins/blank-slate/admin/general.php)

- Adds action to `after_setup_theme` to prevent users that can't update core from seeing update notice.
- Adds action to `admin_enqueue_scripts` to enqueue admin styles and scripts.

#### [plugins/blank-slate/admin/bar.php](plugins/blank-slate/admin/bar.php)

- Filters `show_admin_bar` to hide admin bar on front-end.

#### [plugins/blank-slate/admin/menu.php](plugins/blank-slate/admin/menu.php)

- Adds action to `admin_menu` to move Media under all the post types.
- Adds action to `admin_menu` to remove editor menu pages.

#### [plugins/blank-slate/admin/tinymce.php](plugins/blank-slate/admin/tinymce.php)

- Adds action to `admin_init` to add TinyMCE stylesheet.
- Filter `bs_editor_style` to modify.

#### [plugins/blank-slate/admin/new-user-email.php](plugins/blank-slate/admin/new-user-email.php)

-

#### [plugins/blank-slate/admin/featured-icon.php](plugins/blank-slate/admin/featured-icon.php)

-

#### [plugins/blank-slate/admin/dashboard-widgets.php](plugins/blank-slate/admin/dashboard-widgets.php)

- Filters `wp_dashboard_setup` to remove WordPress News widget.

#### [plugins/blank-slate/admin/media.php](plugins/blank-slate/admin/media.php)

-

#### [plugins/blank-slate/admin/users.php](plugins/blank-slate/admin/users.php)

- Filters `manage_users_columns` to remove posts column from user list screen.
- Filters `user_contactmethods` to add and remove fields on user edit screen.

#### [plugins/blank-slate/admin/settings-blank-slate.php](plugins/blank-slate/admin/settings-blank-slate.php)

-

#### [plugins/blank-slate/admin/settings-contact.php](plugins/blank-slate/admin/settings-contact.php)

-

#### [plugins/blank-slate/widgets/section-navigation.php](plugins/blank-slate/widgets/section-navigation.php)

- Widget Section Navigation makes list with `bs_list_contextually`.

#### [plugins/blank-slate/theme/meta.php](plugins/blank-slate/theme/meta.php)

- Filters `wp_title` to add blog name, description, page number.
- Function `bs_description` intended for description meta tag. Apply filter `bs_description`.

#### [plugins/blank-slate/theme/wp_head.php](plugins/blank-slate/theme/wp_head.php)

-

#### [plugins/blank-slate/theme/scripts.php](plugins/blank-slate/theme/scripts.php)

-

#### [plugins/blank-slate/theme/excerpt.php](plugins/blank-slate/theme/excerpt.php)

-

#### [plugins/blank-slate/theme/content.php](plugins/blank-slate/theme/content.php)

-

#### [plugins/blank-slate/theme/classes.php](plugins/blank-slate/theme/classes.php)

-

#### [plugins/blank-slate/theme/support.php](plugins/blank-slate/theme/support.php)

-

#### [plugins/blank-slate/theme/images.php](plugins/blank-slate/theme/images.php)

-

#### [plugins/blank-slate/theme/format-meta.php](plugins/blank-slate/theme/format-meta.php)

-

#### [plugins/blank-slate/theme/layouts.php](plugins/blank-slate/theme/layouts.php)

-