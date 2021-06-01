All codes will be deployed from the github repository to the server automatically:
- Push into the release branch will trigger the deploy onto the live server 
- Push into the develop branch will trigger the deploy onto the test server

The deploy will be using [AWS CodePipeline](https://aws.amazon.com/codepipeline/) to do continuous integration & delivery

