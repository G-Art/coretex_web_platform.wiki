# Module generation

Coretex platform has an ability to generate a new module using Gradle command ```./gradlew moduleGen```

There are two possible types of modules (_regular_ and _web_)

Each of these modules has a specific set of parameters.

## Regular module generation

Regular modules using to encapsulate server logic that dedicated to using as a library.

To generate regular module structure use command ```./gradlew moduleGen -Parchetype=regular_module```

This command has the following parameters that can be defined bay two ways.
1) Define like additional parameters to command example: -Pparam=parm_value
2) Will prompt additional params after executing ```./gradlew moduleGen -Parchetype=regular_module```

### Prams for regular module:

 * **projectPath**  => Path where module will be generated (example: _/modules/test/archetype_)
 * **projectName**  => Name of the project folder
 * **moduleName**   => Module name defined for platform
 * **packagePath**  => Source package path (example: _com/coretex_)

Module structure will be generated automatically and all absent folders and file will be generated

Full command example: ```./gradlew moduleGen -Parchetype=regular_module -PprojectPath=/modules/example -PprojectName=exampleProject -PmoduleName=exampleModule -PpackagePath=com/example/project```

## Web module generation

Web module has few differences in comparison with regular module. 
The structure is similar but additionally exist web.xml file and preconfigured folder structure to creating front-end part.
Each web module will be deployed to a separate context path. 

_**Note**: make sure that the newly defined context path hasn't conflict with already exist._

### Prams for web module:

 * **projectPath**    => Path where module will be generated (example: _/modules/test/archetype_)
 * **projectName**    => Name of the project folder
 * **moduleName**     => Module name defined for platform
 * **packagePath**    => Source package path (example: _com/coretex_)
 * **webContextPath** => Context path for separate context deployment

Full command example: ```./gradlew moduleGen -Parchetype=web_module -PprojectPath=/modules/example -PprojectName=exampleProject -PmoduleName=exampleModule -PpackagePath=com/example/project -PwebContextPath=example```

### All available modules info

If execute the following command ```./gradlew moduleGen  --no-daemon -DallArchetypes``` you will get JSON formated description list of modules 
