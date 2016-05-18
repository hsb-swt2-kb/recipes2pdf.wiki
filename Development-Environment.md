# Installation
## Requirements
- [git](https://git-scm.com/downloads)
- [gradle](http://gradle.org/gradle-download/) or use project delivered gradlew:
```
sudo chmod +x gradlew
./gradlew -v
```

## Init
```
git clone https://github.com/hsb-swt2-kb/recipes2pdf.git
cd recipes2pdf
open project with IntelliJ (recommended)
gradle ideaModule or
gradle eclipse (untested)
```
To generate your project files again (in rare cases, e.g. corrupted project files or added dependency to `build.gradle`) use
```
gradle cleanIdea ideaModule
```
## Gradle Usage
Make changes, build, execute class with main method. Repeat

[[images/dev-environment/intellij-gradle-sidebar.png]]

### Instrumentation failed
There is a bug in the instrumentation plugin for gradle that is neccessary for the database orm library: after executing build the gradle daemon crashes. A second build is not possible for some minutes.

[[images/dev-environment/intellij-gradle-instrumentation-failed.png]]

####Workaround:
Calling gradle with command line argument `--no-daemon` is a workaround to build as often as you want to. You can add this to your default run configuration for the project. That way `gradle build` is executed whenever you run the code. This has a positive side-effect: You don't need to use the gradle sidebar to do this.

[[images/dev-environment/intellij-gradle-instrumentation-workaround.png]]

####Workaround2:
Executing `gradlew --stop` Stops all deamons. After this you can use `gradle buid` (and the gradle sidebar) as normal.
