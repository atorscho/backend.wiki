[![Settings](http://i1121.photobucket.com/albums/l510/atorscho/The%20Backend/9c324826-1505-4aa6-a914-4b20ab3077e2_zps252d4604.png?t=1420897275)](http://i1121.photobucket.com/albums/l510/atorscho/The%20Backend/Settings_zpscfc415fb.png?t=1420897276)

The Backend uses settings to configure the site.

All settings are stored in the DB in `settings` table. Each setting belongs to a group in `setting_groups`.

Let's take the first setting as an example. Its structure:
- `group_id`: 1
- `name`: Site Name
- `handle`: siteName
- `value`: Backend
- `default`: Backend
- `description`: Will be used in "title" tag and headings.

## Usage

To use a setting in a controller or a view, simply use the `getSetting()` function.

```html
<title>User Profile « Users « Backend</title>
```

can be rewritten to

```html
<title>User Profile « Users « {{ getSetting('siteName') }}</title>
```

This way you keep it dynamic and configurable. Feel free to propose new settings for better configuration.