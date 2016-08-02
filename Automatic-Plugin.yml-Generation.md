> This guide assumes that you have followed the steps outlined in the previous guide '[Getting Started](https://github.com/Acquized/AnnotationsX/wiki/Getting-Started)' and have already set up your environment accordingly. If you have not yet read said article, please go ahead and read it before continuing with this one.

To automaticly generate a `plugin.yml` on Compiling, we need to first configure our IDE/Build Tool to listen to the AnnotationsX PluginYaml Processor.

## Maven
If you are using Maven or another similar build-system you can configure the `maven-compiler-plugin` to listen for the PluginYaml Processor. The procedure of doing so in Maven will be outlined below - you should be able to repeat this steps for your respective build-system as well.

You will need to add the following to your `<build>` section inside of your pom.xml:
```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>2.3.2</version>
            <configuration>
                <annotationProcessors>
                    <annotationProcessor>cc.acquized.annotationsx.pluginyaml.PluginYamlProcessor</annotationProcessor>
                </annotationProcessors>
            </configuration>
        </plugin>
    </plugins>
</build>
```
That's it! If you run now `mvn package` or `mvn compile`, the `maven-compiler-plugin` will remove all `@Plugin`, `@Dependencies`, `@SoftDependencies` and `@LoadBefore` Annotations and put its values inside the plugin.yml.

## Non-Maven Users
If you are not using Maven as your build-system you will have to manually configure your IDE's Compiler to listen for the PluginYaml Processor (`cc.acquized.annotationsx.pluginyaml.PluginYamlProcessor`). You can find Step-by-step Tutorials for the most popular IDEs below:
* [Eclipse](https://www.eclipse.org/jdt/apt/introToAPT.php)
* [IntelliJ IDEA](https://www.jetbrains.com/help/idea/2016.2/annotation-processors-support.html)
* [NetBeans](https://netbeans.org/kb/docs/java/annotations.html)

After we successfully set up our Build Tool/IDE to listen for the Annotation Processor, we need to annotate our **Main** Class with the `@Plugin` Annotation. You can see a example Main Class below:
```java
package com.example;

import cc.acquized.annotationsx.api.Provider;
import cc.acquized.annotationsx.pluginyaml.annotations.Plugin;
import cc.acquized.annotationsx.pluginyaml.annotations.dependencies.Dependencies;
import cc.acquized.annotationsx.pluginyaml.annotations.dependencies.LoadBeforePlugins;
import cc.acquized.annotationsx.pluginyaml.annotations.dependencies.SoftDependencies;
import cc.acquized.annotationsx.pluginyaml.extension.PluginYamlService;

@Plugin(name = "ExamplePlugin", version = "420.69.88", description = "A example Plugin",
        authors = { "Acquized" }, website = "http://example.com", prefix = "EP")
@Dependencies({ "Vault" })
@LoadBeforePlugins({ "Aero" })
@SoftDependencies({ "ItemBuilder" })
public class ExamplePlugin extends JavaPlugin implements Provider<PluginYamlService> {

    // ...

}
```
The Annotations `@Dependencies`, `@LoadBeforePlugins` and `@SoftDependencies` are optional. The only required arguments in the `@Plugin` Annotation are `name` and `version`.