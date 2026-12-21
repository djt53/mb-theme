# mb-theme

Micro.blog theme for mb.davidtingle.com, matching davidtingle.com: same colours, system font, highlighted links, 48rem column and header (with nav back to the main site).

Built on [microdotblog/theme-blank](https://github.com/microdotblog/theme-blank), which supplies Micro.blog's special templates (feeds, archive, `/photos/index.json`, podcasts). The site's own templates are `layouts/index.html`, `layouts/_default/single.html` and `list.html`, the partials, and `static/css/site.css`.

`site.css` loads after Micro.blog's per-site `custom.css`, so the theme's link colours win over any custom CSS.
