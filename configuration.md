## Site configuration

You will see  `params.toml` `config.toml` and  `menu.toml` file in the `exampleSite folder`. <br>

### **`params.toml`**
`params.toml` which gives you the ability to configure your site, such as changing  `logo, Favicon`. <br>

#### Changing logo and logo-height
```
logo = "images/logo.png"
logo_width = "100x"
```

#### Changing Favicon
```
favicon = "images/favicon.png"
```

#### Changing Contact form action
```
# Contact form action
contact_form_action = "#"  #contact form works with https://formspree.io
```

#### Changing Copyright
```
copyright = "Copyright  &copy; 2021, All rights reserved. <br> Design & Develop by [GetHugoThemes](https://themefisher.com)"
```

#### Changing Social Icons
```
[[social]]
icon = "fab fa-facebook-f"
link = "#"

[[social]]
icon = "fab fa-twitter"
link = "#""
```

#### Changing Copyright
```
copyright = "Copyright  &copy; 2021, All rights reserved. <br> Design & Develop by [GetHugoThemes](https://themefisher.com)"
```

### **`config.toml`**
You will see `config.toml`file in the `exampleSite folder`. which gives you the ability to configure your site, such as changing `site title name, theme name`.

##### Changing site title
```
title = "Techfeed - Personal Blog Template"
```
#### Changing theme
```
theme = "techfeed"
```

### **`menus.toml`**
`menus.toml` gives you the ability to configure your site, such as `site title name, theme name`.

#### Navigation
Navigation is a loop item, so you can add more menu items by copying its loop, or you can remove it also.

Navigation loop starts with `[[menu.main]]` heading.

- name is for the navigation item name.
- URL is for the page URL, just give the page name here, it will automatically add the base URL from your site. like if you want to give the about page URL here, just type URL = about.
- weight is for your navigation sorting, the smaller number weight will show first.
- For dropdown menu you need to add another attribute called hasChildren = true and remove URL. then give 1 tab space for understanding Hugo that is a children's menu item. Then copy and paste this [[menu.main]] again, then give the parent = attribute here. parent name should be the dropdown item name, then give the page name and URL.

### **`config.toml on root folder`**
In this root folder you will see a file called config.toml. which gives you the ability to add third party plugins from here very easily, changing primary-color or font-family.

#### Colors and Font
When someone buys a theme, they usually change the theme default colors, someone also changes the fonts.

```
[params.variables]
primary_color = "#c8ab77"
white = "#ffffff"
black = "#000000"
dark = "#333333"
gray = "#f6f6f6"
body_color = "#fff"
border_color = "#ACB9C4"
```

#### Plugins
We used many third-party plugins to build a theme, such as `bootstrap`, `jQuery`, `icon pack `etc. To maintain plugins easily, we build a custom loop, so the user can easily understand which plugins we used, or add more plugins in this loop.

#### CSS plugins loop item
```
# css plugins
[[params.plugins.css]]
link = "plugins/bootstrap/bootstrap.min.css"
```
##### JS plugins loop item
```
# js plugins
[[params.plugins.js]]
link = "plugins/bootstrap/bootstrap.min.js"
```## Site configuration

You will see  `params.toml` `config.toml` and  `menu.toml` file in the `exampleSite folder`. <br>

### **`params.toml`**
`params.toml` which gives you the ability to configure your site, such as changing  `logo, Favicon`. <br>

#### Changing logo and logo-height
```
logo = "images/logo.png"
logo_width = "100x"
```

#### Changing Favicon
```
favicon = "images/favicon.png"
```

#### Changing Contact form action
```
# Contact form action
contact_form_action = "#"  #contact form works with https://formspree.io
```

#### Changing Copyright
```
copyright = "Copyright  &copy; 2021, All rights reserved. <br> Design & Develop by [GetHugoThemes](https://themefisher.com)"
```

#### Changing Social Icons
```
[[social]]
icon = "fab fa-facebook-f"
link = "#"

[[social]]
icon = "fab fa-twitter"
link = "#""
```

#### Changing Copyright
```
copyright = "Copyright  &copy; 2021, All rights reserved. <br> Design & Develop by [GetHugoThemes](https://themefisher.com)"
```

### **`config.toml`**
You will see `config.toml`file in the `exampleSite folder`. which gives you the ability to configure your site, such as changing `site title name, theme name`.

##### Changing site title
```
title = "Techfeed - Personal Blog Template"
```
#### Changing theme
```
theme = "techfeed"
```

### **`menus.toml`**
`menus.toml` gives you the ability to configure your site, such as `site title name, theme name`.

#### Navigation
Navigation is a loop item, so you can add more menu items by copying its loop, or you can remove it also.

Navigation loop starts with `[[menu.main]]` heading.

- name is for the navigation item name.
- URL is for the page URL, just give the page name here, it will automatically add the base URL from your site. like if you want to give the about page URL here, just type URL = about.
- weight is for your navigation sorting, the smaller number weight will show first.
- For dropdown menu you need to add another attribute called hasChildren = true and remove URL. then give 1 tab space for understanding Hugo that is a children's menu item. Then copy and paste this [[menu.main]] again, then give the parent = attribute here. parent name should be the dropdown item name, then give the page name and URL.

### **`config.toml on root folder`**
In this root folder you will see a file called config.toml. which gives you the ability to add third party plugins from here very easily, changing primary-color or font-family.

#### Colors and Font
When someone buys a theme, they usually change the theme default colors, someone also changes the fonts.

```
[params.variables]
primary_color = "#c8ab77"
white = "#ffffff"
black = "#000000"
dark = "#333333"
gray = "#f6f6f6"
body_color = "#fff"
border_color = "#ACB9C4"
```

#### Plugins
We used many third-party plugins to build a theme, such as `bootstrap`, `jQuery`, `icon pack `etc. To maintain plugins easily, we build a custom loop, so the user can easily understand which plugins we used, or add more plugins in this loop.

#### CSS plugins loop item
```
# css plugins
[[params.plugins.css]]
link = "plugins/bootstrap/bootstrap.min.css"
```
##### JS plugins loop item
```
# js plugins
[[params.plugins.js]]
link = "plugins/bootstrap/bootstrap.min.js"
```