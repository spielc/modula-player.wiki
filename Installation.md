# Installation

Installation is not really complicated. At the moment we are not providing installers and thus you have to build it yourself.

One word of warning: Development was done **exclusively** under Linux and till now there is no experience if/how the current implementation is working under other operating systems. 

## Prerequisites

Actually you only need Git and a Java8. The git repository contains everything else!

## Instructions

1. Clone the repo  
   git clone https://github.com/spielc/modula-player.git
2. Change into the generated subdirectory (the default would be modula-player)
3. Execute gradlew-script (or gradlew.bat on windows) to build the executable jar
   ./gradlew :org.bragi.application:export.launch
4. If the build was successful the executable jar can be found under org.bragi.application/generated/distributions/executable/launch.jar and can be launched with java -jar <path_to_executable_jar>