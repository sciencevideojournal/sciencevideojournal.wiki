If root directory = `GitHub/sciencevideojournal`

# Add a new page inside `content` folder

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

4. Add new folder to navigation menus in `root/config/_default/menus.toml` file. Add a new section where the `url` param equals the new folder's name e.g. 

```
[[main]]
  name = "Mission"
  url = "mission/"
  weight = 20
```

5. Add new folder to main banner page (optional)