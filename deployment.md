## Deploying in an orderly manner.

### What is deployment?

### What software solutions are there?
Heroku

### What solution will I choose?
**travis ci** org (*not travis-ci.com*)

Because of the ease of use, visibility and free plan it offers.

## Continuous deployment

### What is it and why!
Continuous deployment, deploying for the lazy, because it is done by a tool. 

### How
prerequisites:
* ruby 2.6 or later
* Installed the Heroku CLI
* account on travis CI ([org](https://travis-ci.org/))
* Make sure your Heroku app has the same name as your repository.

1. Install the travis CLI  
`gem install travis --no-document`

2. Get your Heroku API key:  
    * go to [account settings](https://dashboard.heroku.com/account)
    * Find the API key section
    * Reveal and copy the API key



Create a .travis.yml file  
>for a node application that you want to host on Heroku, you can use the following code.
`$YOUR_SECURE_KEY` will be replaced with the generated key from the following command:  
$ `travis encrypt $(PASTE_YOUR_HEROKU_API_KEY) --add deploy.api_key --org`
```yml
language: node_js
node_js:
- lts/*
cache: npm
deploy:
  provider: heroku
  api_key:
    secure: $YOUR_SECURE_KEY
```



### So many solutions
[CircleCI](https://circleci.com/)  
[Travis CI](https://travis-ci.com/)  
[Jenkins](https://www.jenkins.io/)  
[Drone.io](https://drone.io/)  

## Sources
https://docs.travis-ci.com/user/status-images/  
https://docs.travis-ci.com/user/deployment/heroku/  
https://stackoverflow.com/questions/51925918/issues-with-deploying-to-heroku-via-travis-ci  
https://docs.travis-ci.com/user/tutorial/  
https://docs.travis-ci.com/user/deployment/heroku/  
https://dev.to/theloneking/deploy-a-node-app-to-heroku-using-travis-ci-37bh  
https://docs.travis-ci.com/user/deployment-v2/providers/heroku/