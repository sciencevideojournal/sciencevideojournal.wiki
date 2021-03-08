# RStudio

1. **"Serve Site"**
    * This launches a locally rendered version of the website. blogdown/hugo page content is not stored natively as HTML _prior to running hugo build_. So the server essentially renders the markdown files as they would appear on the web. Serving the site will allow you to preview changes/edits to pages in real time locally. 
    * `blogdown::hugo_build()` 
    * OR `Rstudio Addins > Serve Site`

2. **"New Post"**
    * This step creates a new Rmarkdown file that is the template for an HTML page that eventually gets built
    * `blogdown::new_post(title = "Spittin hot fire",
                   ext = '.Rmarkdown',
                   subdir = "post")
    * OR `Rstudio Addins > New Post` 

3. **Publish**
    * Restart R
    * `blogdown::hugo_build()` 
        * this should create a folder named `public/` in the root directory
    * `git push` to master branch 
    * OR drag-drop `public/` folder into Netlify website management page