# How to create and set-up a new React project
## Github
* Create your new repository
## TeamCity
* Create your new TeamCity project
* In your new project, create the Build configuration and add the following build steps:
  * Runner type = Command line, Step name = Install dependencies, Custom script = npm install
  * Runner type = Command line, Step name = Lint, Custom script = npm run lint
  * Runner type = Command line, Step name = Run tests, Custom script = npm run test:coverage
  * Runner type = Command line, Step name = Bundle, Custom script = npm run build
## S3 Bucket
* In Services, search for s3 and locate smbc-react-assets
* For each environment, create a new folder for the repo (No bucket settings for encryption)
## TeamCity
* Create the Integration (Int) configuration and add the following build step:
  * Runner type = Command line, Step name = S3 bucket, Custom script = aws s3 cp dist/ <s3 bucket file path> --recursive --acl "public-read" --metadata-directive REPLACE --cache-control no-cache,no-store,must-revalidate
* Add the general settings (can be copied from direct-debit or reductions)
* Add artifact path to Build
* Add artifact dependency to Int (check the box for clean destination path)
* Repeat the build step for Qa, Staging, and Prod **Remember to change the file path in the custom script for each one**
* Add snapshot dependency to Int, Qa, Staging, and Prod
* Set triggers (Int = Finish build trigger, Qa/Staging/Prod = no triggers)
## React project
* Add a package.json
* You can add packages manually, but it's probably quicker and easier to copy this from a similar repo and remove the packages you know you wont need. 
* Run npm install
* Add .gitignore with the following:
  * node_modules/*
  * build/*
  * .env.local
  * package-lock.json
  * .vscode/*
  * coverage/*
  * dist/*
* Add setupJest.js and insert 
  * global.fetch = require('jest-fetch-mock')
* Push to github
## Frontend
* Add a Controller (empty MVC) and setup (use direct-debit or reductions for reference)
* Add a View folder for the feature and inside that create an index (copy the contents from direct-debit or reductions and amend as needed - **Make sure you use _layout-semantic**)
* Add the feature to the ReactAppsConfiguration for each environment in the app-config/appsettings for each environment (make sure the s3 bucket path is correct for each environment)
* Add a feature flag to each appsettings (Base = false, Local/Int/Qa = true, Staging/Prod = false)
* Add the feature flag check to the Controller
## React project
* Create .babelrc and copy the content from direct-debit or reductions
* Create .eslintrc and copy the content from direct-debit or reductions
* Create .prettierrc and copy the content from direct-debit or reductions
* Create webpack.config.js and copy the content from direct-debit or reductions
* Create index.html and copy the content from direct-debit or reductions (make sure you have all 3 stylesheet links)
* Create a folder called src
  * Inside src create index.js (you can copy the contents from direct-debit)
  * Inside src create a folder called components
    * Inside components create a folder called App and a folder called Provider and a folder called Dog
      * Inside Provider create index.js and follow direct-debit as a guide for the contents
      * Inside Dog create index.js and create a component page called Dog (you can use direct-debit as a guide)
      * Inside App create index.js and follow direct-debit as a guide for the contents
  * Inside src create a folder called context
    * Inside context create index.js and copy from direct-debit
* Run npm start and navigate to the page you set up in App index.js and you should see your page
