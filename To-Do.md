##### plugins/blank-slate

- [plugins/blank-slate/admin/settings-blank-slate.php](../blob/master/plugins/blank-slate/admin/settings-blank-slate.php)  
name="blank_slate_settings[format]" value="gallery"
- [plugins/blank-slate/admin/layouts.php](../blob/master/plugins/blank-slate/admin/layouts.php)  
Problem with get_post_types(). Blank Slate is first plugin called, so it can't catch post types created by other plugins. Like Jetpack.
- [plugins/blank-slate/admin/settings-contact.php](../blob/master/plugins/blank-slate/admin/settings-contact.php)  
Remove social networks and use something in Jetpack instead?
- [plugins/blank-slate/admin/admin_fields.php](../blob/master/plugins/blank-slate/admin/admin_fields.php)  
Make completely flexible for any use.
- [plugins/blank-slate/admin/settings-contact.php](../blob/master/plugins/blank-slate/admin/settings-contact.php)  
Update to accommodate admin_fields() changes.
- [plugins/blank-slate/admin/nav-menus.php](../blob/master/plugins/blank-slate/admin/nav-menus.php)  
Add hash field to advanced menu properties. Append hash to URL. If URL == current page, do not print URL.
- [plugins/blank-slate/theme/body_class.php](../blob/master/plugins/blank-slate/theme/body_class.php)  
Add posttype-name and taxonomy-term to body_class.
- [plugins/blank-slate/admin/layouts.php](../blob/master/plugins/blank-slate/admin/layouts.php)  
Change layouts to a taxonomy added to every applicable post type. The above body_class change will do the rest and the UI will be built in.
- Put custom fields back. Can use this if not ACF.
- Move Excerpt box above Content
- Add to Blank Slate Settings screen
    - Toggle Post Formats
    - Toggle scheduled post types
- Post Formats Meta
    - Load according to post format, then listen to post format radiobox changing to switch out without waiting for save.
    - Link: Source URL, Source Name
    - Quote: Source Name, Source Details
- Blank Slate activation
    - Delete sample comment, post, page
    - Create Home and Blog pages
    - Set front page to Home, posts page to Blog
    - Set permalinks
    - Uninstall Hello Dolly and Akismet plugins
    - Uninstall 2010-2014 themes
    - Clear tagline (general settings)
    - Change timezone to New York
    - Week starts on Sunday
    - Do not convert emoticons to graphics
    - Medium image size to 320
    - Large image size to 800
    - Do not organize uploads into folders
- Make new image sizes visible in WordPress UI
- Finish format meta box
- Reorganize files to folders that make more sense.
- Ditch all the objects?
- blank-slate / admin / contact.php / bs_get_social_urls()
- blank-slate / admin / contact.php / bs_get_share_urls()
- blank-slate / admin / contact.php / bs_share_links() Full markup, accepts printf layout
- blank-slate / theme / images.php / img_caption_shortcode - Remove altogether?
- format-meta - Add Source Name. Save all format meta as one array?
- Add Open Graph meta tags via wp_head hook
- bs_nav_menu : Add role="navigation" to <nav>
- Move admin notices above screen tabs?
- Media categories, add filter to list screen
- Scheduled post types
    - What if I want an events calendar and a conferences post type and something else, but they need to be separate with separate views, but I want them all future dated? This.
    - Admin screen to select which post types are scheduled.
    - Adds "Occurs on" date picker right below "Published on" and mimics its functionality.
    - Sorts posts by occurs on date, everywhere.
    - That's it. Location, times, and whatever else should be handled by ACF and calendar view should be handled by the theme. Maybe the plugin somehow offers a function for calendar view? But doesn't change by default.
- Add address 2 line to Settings/Contact
- Layout classes
    - Just put a class on the body.
    - Are for changing some styles.
    - Can select multiple, so checkboxes.
    - is_layout_class()
- Layout templates
    - Are like page templates, but for all post types. For drastically changing markup.
    - Select only one, so select input.
    - is_layout_template()
- Add classes to nav.section subnav that tell what it contains
    - post-type-page, tax-category, etc
- Set up Settings/Contact so add_settings_field() works on it
    - Then This Website can add to it
- Post type archive on a page. Could be shortcode? Might need to be page template so pagination will work.
- Methodology for calling template parts with shortcodes.
    - Probably using a global variable, $template['file-name']['variable'].
    - So another template file does global $template; $template['reviews']['title'] = 'Read these reviews';
    - And a shortcode does global $template; $template['reviews']['title'] = 'Reviews for this page';
    - And the template file does global $template; echo $template[__file__]['title'];
- Set layout classes in Blank Slate settings. Currently hard coded.
    - Or maybe not? Since layout classes are supposed to affect the theme. So anyone who modifies the classes will need to modify the theme files, too. So maybe make this a hook for This Website.

##### themes/blank-slate

- Enhance toggle-class.js to work with form elements
- Add parts/face.php
- Remove header-int.php and footer-int.php
- Cornerstone settings file. Goal would be to never touch Cornerstone. So could udpate it anywhere without losing site-specific settings. Would require a lot of if(!isset()).