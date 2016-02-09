Add an environment variable to your Simple Data Pipe app in one of 2 ways. You can:


<ul> 
<li><a href="#cf">use Cloud Foundry</a><p>or</p></li>
<li><a href="#bluemix">use the Bluemix user interface</a></li>
</ul>

<a name="cf"></a>
##Use Cloud Foundry

The following example illustrates how to create an environment variable WEATHER weather service instance and bind it to the Simple Data Pipe (simple-data-pipe) application.

1. If this is the first time you are using the Cloud Foundry command line interface, [download and install the software](https://github.com/cloudfoundry/cli/releases). 

2. Open a command prompt and connect to Bluemix, by following the prompts.
  ````
  $ cf login
  ````
 > _**Tip:** You remain logged in until you explicitly log out using the `cf logout` command. You therefore don't have to log in every time you want to use the command line interface._

3. Create an environment variable named _weather_ and assign a value of `my\_weather\_service\_instance\_name` by entering the following command:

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



<a name="bluemix"></a>
##Use the Bluemix user interface

How to create a user-defined environment variable in the Bluemix Web Console (for a previously deployed Simple Data Pipe application).

1. [Open the Bluemix web console](https://console.ng.bluemix.net/) and log in using your IBM ID.

2. Open the __DASHBOARD__.

3. Select the space into which the Simple Data Pipe application has been deployed.

 > _**Tip:** If you cannot locate the space, make sure you are using the correct org._

4. Locate the __Simple Data Pipe__ application tile and click it.

5. From the right-hand menu, select  __Overview > Environment Variables__.

6. Click the _USER\_DEFINED_ tab.

7. Click __ADD__.

8. Enter the desired _Name_ and _Value_.

9. Click __SAVE__.

10. Return to the __DASHBOARD__.

11. Locate the __Simple Data Pipe__ application tile and click on the cog on the right hand side.

12. From the drop down menu select __Restart App__.



