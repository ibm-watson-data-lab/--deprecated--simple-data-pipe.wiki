
The following example illustrates how to create an environment variable WEATHER weather service instance and bind it to the Simple Data Pipe (simple-data-pipe) application.

1. If this is the first time you are using the Cloud Foundry command line interface, download and install the software. 

  [Open this link](https://github.com/cloudfoundry/cli/releases).

2. Open a command prompt and connect to Bluemix, by following the prompts.
  ````
  $ cf login
  ````
 > Pro Tip: You remain logged in until you explicitly log out using the `cf logout` command. You therefore don't have to log in every time you want to use the command line interface.

3. Create an environment variable named _weather_ and assign a value of _my_weather_service_instance_name_.
  ````
  $ cf set-env simple-data-pipe weather my_weather_service_instance_name 
  ````
4. Restage the application.
  ````
  $ cf restage simple-data-pipe
  ````

5. Verify that the environment variable is set for the application.

  ````
  $ cf env simple-data-pipe
  ````




