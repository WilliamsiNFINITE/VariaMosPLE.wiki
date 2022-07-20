# Cypress Dashboard

Cypress dashboard can be used to track the results from the tests run by cypress in Github Action or locally.
Here is the link to be added to the dashboard (expires on 19 August 2022) : https://dashboard.cypress.io/invitation/8a5232bc-eeb0-4255-a9e3-bebbfc68cce8

For any request, [send me a mail](mailto:williams.hoarau@ensta-bretagne.org)


## Cypress installation

Cypress is saved in the project as a dependency in the package.json file. 
To install run the following command in the source repository : 
```command
npm install
```

## How to record 

### Locally
To run the end-to-end tests locally with cypress you need to run the following commands

```command
cypress run --record --key 39e6749b-822a-4c03-8157-1c881620f6ef
``` 

Make sure the application is running in an other terminal with the command
```comand
npm start
```
 
I also suggest to refer to [this page](https://github.com/WilliamsiNFINITE/VariaMosPLE/wiki#launching-e2e-tests-with-cypress) of the wiki about the tests. 

### Github Action

Tests are currently run automatically in Github Action after each push on the main branch.
It can also be run manually is required.


## How to look for bugs

All runs can be found [there]( https://dashboard.cypress.io/projects/uzvtfu/runs)

After the test suites are run locally or on Github Actions, cypress will give a link to the run as shown bellow :

```console

====================================================================================================
  (Run Finished)
SpecTestsPassingFailingPendingSkipped
  ┌────────────────────────────────────────────────────────────────────────────────────────────────┐
  │✖documentation.spec.js01:3417134--│
  └────────────────────────────────────────────────────────────────────────────────────────────────┘
✖1 of 1 failed (100%)01:3417134--
───────────────────────────────────────────────────────────────────────────────────────────────────────
  Recorded Run: https://dashboard.cypress.io/projects/uzvtfu/runs/16
Error: Cypress tests: 4 failed

```

After clicking on the link, you will be taken to a webpage similar to the following, where you will have an overview with the failing tests : 

![image](https://user-images.githubusercontent.com/91114817/179969999-3970a7f3-f711-4663-aa01-933b0bfbb927.png)

If you click on one error, you can directly open github to the line that is responsible for it :  

![image](https://user-images.githubusercontent.com/91114817/179971497-52b143d0-d55e-4f83-8d49-c43e8220715f.png)

Moreover, you will have the possibility to see a screenshot or a video of what went wrong : 

![image](https://user-images.githubusercontent.com/91114817/179971743-6a41513a-41ee-4a4a-a8de-b627cfb8135b.png)

## More

You can take a look to [my youtube videos](youtube) that explains this page with more details.



