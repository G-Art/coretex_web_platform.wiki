## Build 
After [installation](Installation) you have to build and init DB by generated sql script

To run build you need to perform simple Gradle 'build' instruction in the project directory

Example:
```
./gradlew build
```

To clean up all generated Items, SQL scripts, etc. You need to perform 'clean' instruction
Example:
```
./gradlew clean
```

You also can combinate this two instruction:

```
./gradlew clean build 
```

After the build you have to run generated sql script that will be available in the directory 
(**[projectPath]/tmp/sql/init_sql_schema.sql**)

Enjoy!!!