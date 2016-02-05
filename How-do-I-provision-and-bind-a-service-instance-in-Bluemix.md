## Using the Bluemix web console

## Using the Cloud Foundry client
The following example illustrate how to create a weather service instance and bind it to the Simple Data Pipe application.

1. If this is the first time you are using the Cloud Foundry command line interface, download and install the software. 

  [Open this link](https://github.com/cloudfoundry/cli/releases).

2. Open a command prompt and connect to Bluemix, by following the prompts.
  ````
  $ cf login
  ````
 > Pro Tip: You remain logged in until you explicitly log out using the `cf logout` command. You therefore don't have to log in every time you want to use the command line interface.

3. Create a service instance
  ````
  $ cf create-service weatherinsights Free weather
  ````

4. Bind the service instance to the application.
  ````
  $ cf bind-service simple-data-pipe weather
  ````

5. Restage the application.
  ````
  $ cf restage simple-data-pipe
  ````

6. Verify that the service instance is bound to the application.

  ````
  $ cf services
  ````




