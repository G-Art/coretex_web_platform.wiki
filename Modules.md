# Modules #

## General ##
All modules in CoreTex is regular gradle projects and will be included to build once appears in the platform directory. 

Path in the platform doesn't matter, because of before starting gradle scan all directories and looking for a **build.gradle** file that is an indicator of the module.

The second file that is mandatory for the module is **module.properties** related path is also doesn't matter but should be inside the root module folder

**module.properties** - file that contains specific module configuration properties like *module.name* or *server.contextPath* and so on.

## Spring config ##

Like with module.properties file disposition doesn't matter but name convention does matter.
To automatically using context you have to create spring xml config file with following name convention
{***module.name***}-module-spring.xml

**module.name** - is mandatory parameter for module.properties file 

Also if you create [web module](WebModule) you have to define module-spring.xml like context config location for DispatcherServlet in web.xml