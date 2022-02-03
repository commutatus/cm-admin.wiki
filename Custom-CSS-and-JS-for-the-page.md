**Description:**
When the custom pages are added and you need to style it, You can use the custom JS created by the gem. Right now the gem is using both the Webpacker and asset pipeline. 

Admin related JS are compiled using webpacker. Any custom JS written will be compiled using asset pipeling.

Folder structure:

For JS - `app/assets/javascripts/cm_admin/custom.js`
Create a new file and require it in here.

For CSS - `app/assets/stylesheets/cm_admin/custom.css`
Create a new file and require it in here.