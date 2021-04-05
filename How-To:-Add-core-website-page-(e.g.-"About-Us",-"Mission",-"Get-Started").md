Follow the steps below if you're adding a new "major section" of the website that isn't necessarily recurring content like posts.

* Root directory = `GitHub/sciencevideojournal`

# Add a new content page inside `content` folder

1. Create a new folder inside `root/content/<new_folder>` e.g. `sciencevideojournal/content/mission` 
2. Initialize folder by creating an `MD` file named `_index.md` 
3. Add YAML header to `_index.md` e.g.

```
---
bio: "(>^_^)>"
organizations:
- name: Direct
  url: ""
role: ""
social:
- icon: envelope
  icon_pack: fas
  link: /#contact
- icon: twitter
  icon_pack: fab
  link: https://twitter.com/billy-bob-thornton
- icon: github
  icon_pack: fab
  link: https://github.com/bbthorn
superuser: true
title: Mission
---
```

# Add navigation links to website menu and banner

4. Add new folder to navigation menus in the `root/config/_default/menus.toml` file. Add a new section inside the file where the `url` param equals the new folder's name (case-sensitive) e.g. 

```
[[main]]
  name = "Mission"
  url = "mission/"
  weight = 20
```

# Add content

5. You can add actual content by directly editing the `index.md` file. `hugo_build()` will then convert this markdown file into HTML

# Launch content

6. Serve up new content to web, in R: 

```
blogdown::serve_site() 
blogdown::hugo_build()
```

Then commit and push your changes to the root GitHub repository. wowchemy will serve up the new content within minutes. 

