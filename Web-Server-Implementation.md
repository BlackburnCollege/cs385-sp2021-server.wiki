Webserver:
> config

  * Configuration:Stores Configuration properties regarding the server.
Storing whichever port the server is listening through as well as the webroot where requested files are stored.

Int port - Port being listened through.

String webroot - Location where requested files are stored.

getPort() -Getter for the Port 
returns Current Port configured


setPort() - Setter for the Port 
param port Desired port to be listening to

getWebroot() - Getter for the Webroot 
return Current Webroot location


setWebroot() - Setter for the Webroot 
param webroot Desired location of the webroot


  * ConfigurationException: A subclass of RuntimeException to personalize and group specifically errors in the Configuration classes.


  * ConfigurationManager: Manages the current configuration settings of the server. Allowing current assessment of the configuration filepath as well as functionality to change the configuration filepath.

ConfigurationManager() - Constructor for the ConfigurationManager Class

getInstance() -  Checks if a Configuration Manager has been created If not, creates a new one.


loadConfigurationFile() -  Used to load a configuration file by the path provided using a FileReader and StringBuffer to create a Json String which is then converted into a Configuration Object that our servers


getCurrentConfiguration() - Returns the Current loaded Configuration. Checks to see if there is a current Configuration before completing.





