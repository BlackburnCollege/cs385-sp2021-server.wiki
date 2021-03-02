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


> core

* ServerConnectionWorkerThread:

* ServerListenerThread:


> util

* JSon: The Json class works with reading and writing Json using an ObjectMapper. Parsed Json String into JsonNodes, which are generic containers of elements inside a Json Stream which can contain various fundamental types (integers, booleans, etc) and complex types like objects and arrays. The JsonNodes are then converted to the Configuration class which stores information the Json provides. The class can also do the reverse, converting aConfiguration Object into a JsonNode. It can also change the JsonNodes back into a Json String.

ObjectMapper  myObjectMapper - Provides functionality for reading and writing JSON to and from Plain Old Java Objects or to and from general-purpose JSON Tree Model, as well as related functionality for performing conversions.

default ObjectMapper() - Initializes an ObjectMapper for the class to utilize, configuring  its settings to fail when receiving unknown properties. 

parse() - Parses the Json string and converts it into a JsonNode to be used in the Configuration class for the Web Server.

FromJson() - Parses the JSON string into an Object.

toJson() - Converts the Configuration Object into a JsonNode.

stringify() - Driver method using the GenerateJson method to create a Json String using a JsonNode or Object. This one is not pretty.

stringifyPretty() - Driver method using the GenerateJson method to create a Json
 String using a JsonNode or Object. This one specifically stringifies the object into a "pretty" structure.

generateJson() - Converts JsonNode or any Object into a Json String.



* WebServerDriver(): Driver class for the webserver. Serves as a place to initialize the server, connecting the client to the webpage.











