source: https://bookdown.org/yihui/blogdown/templates.html

The most important directories of a theme are `layouts/` and `static/`. HTML templates are stored under `layouts/`, and assets are stored under `static/`.

The file `archetypes/default.md` defines the default template based on which users can create new posts. In this theme ("Xmin"), default.md only provided empty YAML metadata. 

The `_default/` directory is where you put the default templates for your web pages. (our repo: `GitHub\sciencevideojournal\themes\github.com\wowchemy\wowchemy-hugo-modules\wowchemy\layouts\_default`)

You see a lot of pairs of double curly braces `{{}}`, and that is how you program the templates using Hugo’s variables and functions.

Partial templates (`partials/` are mainly for reusing HTML code. For example, all HTML pages may share very similar <head></head> tags, and you can factor out the common parts into partial templates.

The metadata of a page is included in a <div> element with the class article-meta. **We recommend that you assign classes to HTML elements when designing templates**, so that it will be easier to apply CSS styles to these elements using class names.