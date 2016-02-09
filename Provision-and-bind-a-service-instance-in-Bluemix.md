Create a service instance and bind it to your Simple Data Pipe app in one of 2 ways. You can:


<ul> 
<li><a href="#cf">use Cloud Foundry</a><p>or</p></li>
<li><a href="#bluemix">use the Bluemix web console</a></li>
</ul>


<a name="cf"></a>
##Use Cloud Foundry

The following example illustrates how to create a weather service instance and bind it to the Simple Data Pipe application.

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

<a name="bluemix"></a>
##Use the Bluemix web console

The following example illustrates how to create an _Insights for Weather_ service instance and bind it to a previously deployed the Simple Data Pipe application.

1. Open the Bluemix web console and log in using your IBM ID.

  [Open this link](https://console.ng.bluemix.net/).

2. Open the __DASHBOARD__.

3. Select the space into which the Simple Data Pipe application has been deployed.

 > _**Tip:** If you cannot locate the space, make sure you are using the correct org._

4. Locate the _Simple Data Pipe_ application tile and click it.

5. Click __+ ADD A SERVICE OR API__.

6. In the search box enter the name of the service you want to use, like __Insights for Weather__.

7. Click the tile for the desired servie, like _Insights for Weather_.

8. Enter a service name, like __weather__.

9. Click **Create**.

10. Click **RESTAGE** to restage the application now.




