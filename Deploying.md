All codes will be deployed from the github repository to the server automatically:
- Push into the develop branch will trigger the deploy onto the test server
- Push into the release branch will trigger the deploy onto the live server 

Manual approval stage can be added.

The deploy will be using [AWS CodePipeline](https://aws.amazon.com/codepipeline/) to do continuous integration & delivery

![](https://github.com/altanawealth/development-standard/blob/main/product-page-diagram_CodePipeLine.7b8dd19eb6478b7f6f747d936c2f0b0b66757bbf.png)

