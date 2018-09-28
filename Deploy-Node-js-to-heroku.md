## How to deploy a node js application to heroku

### Steps:

1. Create the applications on heroku:
*    `<repo-name>-staging.herokuapp.com for staging`
*    `<repo-name>.herokuapp.com for production`
2. On the overview tab for each, add Heroku Postgres as an addon.
3. Thereafter you add the heroku environment variables.
4. On the settings tab, add heroku/nodejs as a buildpack to detect the app as a nodejs app.
5. On the deploy tab for each app, click connect to github and grant access. Thereafter, search for the repository name and connect. 
6. On the listing page for all apps, create a new pipeline. Type the pipeline name and create it.
7. Then add the app you want to use in production as the production app.
8. On the pipeline overview page, search for and add the app you want for staging as the staging app.
9. On the production app, go to the deploy tab and then the review app section. Click on the pipeline overview.
10. Click on enable review apps. This will prompt you to add an app.json file to your default branch on github. Just follow the prompts.
11. So on every pull request to your staging branch, a review app will be created.