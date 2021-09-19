This guide shows how to easily create a new module with Skill-Up. For this a machine can be implemented as simple Java classes and only need to be supplemented by a few annotations. 

# Create new maven project
Open Eclipse and go to File -> New -> Other. The following window opens, in which you select maven project: 

![](https://github.com/aljoshakoecher/skill-up/blob/documentation/images/images/MavenProject.JPG)

In the new window check the box for simple project. Choose a workspace location (default or other) and if desired a working set.  

![](https://github.com/aljoshakoecher/skill-up/blob/documentation/images/images/MavenProjectModule.JPG)

Now a groupId and artifactId are required. The groupId uniquely identifies your project across all projects. A groupId should follow Java's package name rules. The artifactId is the name of the jar without version. Name and description are optional. Your maven project is created! 

![](https://github.com/aljoshakoecher/skill-up/blob/documentation/images/images/MavenProjectModule2.JPG)

# Necessary extensions of the POM file

In the package explorer the last entry in the new maven project should be the pom file. At first the file should look like this: 

![](https://github.com/aljoshakoecher/skill-up/blob/documentation/images/images/POMStartModule.JPG)

To create a skill, the following dependency is necessary. This dependency allows to use annotations, which are necessary to recognize the module as such and thus make it usable. Also, the packaging must be added. Defined as a bundle, this bundle can be added to the others in the OSGi framework. More on this later.

![](https://github.com/aljoshakoecher/skill-up/blob/documentation/images/images/POMDependencyModule.JPG)

In order to create a maven project and a bundle, the following plugins are required. 

![](https://github.com/aljoshakoecher/skill-up/blob/documentation/images/images/POMMavenPluginsModule.JPG)

# Create a module

In Package Explorer under the new maven project, right-click on src/main/java -> New -> Package. Add a name for the package. 

![](https://github.com/aljoshakoecher/skill-up/blob/documentation/images/images/ModulePackage.JPG)

Right-click on the new package -> New -> Class. Add a name for the class that represents the module. 

![](https://github.com/aljoshakoecher/skill-up/blob/documentation/images/images/ModuleClass.JPG)

Now the actual module can be created. The created class Module must be provided with an annotation @Module, so that the module is also recognized as such by Skill-Up and is provided for execution. If the annotation is not found yet refresh (F5) or maven -> update project (Alt+F5). The ModuleIRI is required for unique identification. CapabilityIri and description are optional.  

```Java
@Module(moduleIri = "https://my-example-module.com/#ExampleModule", description = "MyModule")
public class ExampleModule {
}
``` 

# Build module
Now the module is as good as finished. Click on Run -> Run Configurations -> Right Click on Maven Build -> New Configuration and fill it in as shown in the picture. It is important that the project of the new module is selected in the base directory. Then click on apply and run. With this the module is ready. 

![](https://github.com/aljoshakoecher/skill-up/blob/documentation/images/images/MavenBuildModule.JPG)

# Use of module

In package explorer, a jar file should have been created in your module project under the target folder. This file can now be placed in the apache felix folder in the include folder.

To use the module, further preparations must be made... 

As soon as the startFelix.bat is started, this module is also registered and provided or if felix is already running, the module is also provided. 