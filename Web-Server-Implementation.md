top package Webserver:


> package config

  * public class Configuration: Stores Configuration properties regarding the server.
Storing whichever port the server is listening through as well as the webroot where requested files are stored.

private Int port - Port being listened through.

private String webroot - Location where requested files are stored.


public int getPort() -Getter for the Port <br/>
@returns Current Port configured

public void setPort(int port) - Setter for the Port <br/>
@param port Desired port to be listening to

public String getWebroot() - Getter for the Webroot <br/>
@return Current Webroot location

public void setWebroot(String webroot) - Setter for the Webroot <br/>
@param webroot Desired location of the webroot


  * public class ConfigurationException extends RuntimeException: A subclass of RuntimeException to personalize and group specifically errors in the Configuration classes.


  * public class ConfigurationManager: Manages the current configuration settings of the server. Allowing current assessment of the configuration filepath as well as functionality to change the configuration filepath.

public static ConfigurationManager myConfigurationManager - Instantiation of itself used to run methods within the class. 

public static Configuration myConfiguration - The current configuration of the web server, containing information regarding the port number and webroot the server is listening to. 


public ConfigurationManager() - Constructor for the ConfigurationManager Class

public static ConfigurationManager getInstance() -  Checks if a Configuration Manager has been created If not, creates a new one.

public void loadConfigurationFile(String filePath) -  Used to load a configuration file by the path provided using a FileReader and StringBuffer to create a Json String which is then converted into a Configuration Object that our servers <br/>
@param filePath The filepath for the configuration file.

public Configuration getCurrentConfiguration() - Returns the Current loaded Configuration. Checks to see if there is a current Configuration before completing.


> package core

* public class ServerConnectionWorkerThread extends Thread: Sub class of Thread. Works with the communication and handling of messages as given to it by the ServerListenerThread. 

private Socket socket - Socket passed onto the worker thread to interact with.

private final static Logger LOGGER - Used to print statements and log various messaged through the execution of the program.


public ServerConnectionWorkerThread(Socket socket) - Constructor for the ServerConnectionWorkerThread class taking in the Socket the class is tasked with interacting with. <br/>
param socket - Socket passed onto the worker thread to interact with. <br/>


@Override <br/>
public void run() - After connecting with the user, the ServerConnectionWorkerThread runs declaring an input and output stream to use, utilizing the input stream to send the html of the webpage to the game player. 


* public class ServerListenerThread extends Thread: A subclass of Thread, using Threads from our server to execute some sort of process with the client connecting to the port the Server is listening to. Accepts the connection from a particular socket. This class will continue accepting connection and creating ServerConnectionWorkerThreads to handle the processes and messaging of each connection.

private int port - The port the thread is listening to. 

private String webroot - The webroot the thread is listening to. 

private ServerSocket serverSocket - Creates a ServerSocket listening to the port acquired from the server's Configuration, and listens for anyone trying to connect.

private final static Logger LOGGER - Used to print statements and log various messaged through the execution of the program.

public ServerListenerThread(int port, String webroot) throws IOExeption - Constructor for our ServerListenerThread <br/>
@param port - The port the Server is listening to. <br/>
@param webroot - The webroot being addressed. <br/>


@Override <br/>
public void run() - The Thread runs while the server is not closed and in good condition, finding the socket connection that accepted (the person searching for the page), and creates a worker page dedicated to specifically answering to the user. 


> package util

* public class JSon: The Json class works with reading and writing Json using an ObjectMapper. Parsed Json String into JsonNodes, which are generic containers of elements inside a Json Stream which can contain various fundamental types (integers, booleans, etc) and complex types like objects and arrays. The JsonNodes are then converted to the Configuration class which stores information the Json provides. The class can also do the reverse, converting aConfiguration Object into a JsonNode. It can also change the JsonNodes back into a Json String.

private static ObjectMapper  myObjectMapper - Provides functionality for reading and writing JSON to and from Plain Old Java Objects or to and from general-purpose JSON Tree Model, as well as related functionality for performing conversions.


private static ObjectMapper defaultObjectMapper() - Initializes an ObjectMapper for the class to utilize, configuring  its settings to fail when receiving unknown properties. <br/>
@return The configured ObjectMapper the class will utilize.

public static parse(String JsonSrc) - Parses the Json string and converts it into a JsonNode to be used in the Configuration class for the Web Server. <br/>
@param JsonSrc The String to be converted into a Json Node. <br/>
@return JsonNode to used in the Configuration class. <br/>
@throws IOException

public static <A> A FromJson(JsonNode node, Class<A> clazz) - Parses the JSON string into an Object. <br/>
@param node The JSON source which is parsed into a JsonNode <br/>
@param clazz The Java Object (Configuration) to parse the Json into an instance of. <br/>
@param <A> The Generic in place of the unknown object return type as it can vary. <br/>
@return Object the Json String is being converted into.

public static toJson(Object obj) - Converts the Configuration Object into a JsonNode. <br/>
@param obj The desired class to be converted to. (Configuration) <br/>
@return Converted Json created from the Object Parameter.

public static String stringify(JsonNode node) throws JsonProcessingException - Driver method using the GenerateJson method to create a Json String using a JsonNode or Object. This one is not pretty. <br/>
@param node The desired JsonNode to be converted into a Json String. <br/>
@return A Json String. <br/>
@throws JsonProcessingException.

public static String stringifyPretty(JsonNode node) throws JsonProcessingException - Driver method using the GenerateJson method to create a Json String using a JsonNode or Object. This one specifically stringifies the object into a "pretty" structure. <br/>
@param node The desired JsonNode to be converted into a Json String. <br/>
@return A Json String. <br/>
@throws JsonProcessingException.

public static String generateJson(Object e, boolean pretty) throws JsonProcessingException - Converts JsonNode or any Object into a Json String. <br/>
@param e The Object to be converted into a Json String. <br/>
@param pretty Boolean stating whether or not to enable indentation
               for this generator, using a default pretty printer
               configured for ObjectMapper. <br/>
@return The desired Json String. <br/>
@throws JsonProcessingException.


* public class WebServerDriver(): Driver class for the webserver. Serves as a place to initialize the server, connecting the client to the webpage.











