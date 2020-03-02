# Reading 5: Heroku Deployment

Introduction:
- Deploying node.js app to Heroku

Set up:
- Need Git
- Install Heroku Command Line Interface
  - Use to scale applications, provision add-ons, and run app locally.
- sudo snap install heroku --classic
- log in
- Check versions

Prepare the app:
- git clone down app

Deploy the app:
- heroku create
  - Can add argument for name
- git push heroku master
- heroku open will open the app on your site

View logs:
- heroku logs --tail to view logs
- ctrl+c to exit