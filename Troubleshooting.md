Here we'll have common problems/errors and instructions on how to tackle them.


# Windows

## Compiling & Running application locally
### Errors
* Stylesheet_link_tag object doesn't support this property or method


Solution: 
1. Stop local server
2. Download node.js https://nodejs.org/en/download/
3. Restart server

-----
* Gems not installing/bundler runs with error "could not create Makefile die to some reason"
Follow this guide. 


Solution: Install the Ruby DevKit
http://jekyll-windows.juthilo.com/1-ruby-and-devkit/

-----

* could not verify the SSL certificate for http://rails-assets.org/


Solution: To connect without using SSL, edit your Gemfile
sources and change 'https' to 'http'.