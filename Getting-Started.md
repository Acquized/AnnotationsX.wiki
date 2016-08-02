Ready to integrate AnnotationsX into your next project? Great, let's start right ahead then!

## Maven
If you are using Maven or another similar build-system such as Gradle you can grab all current and previous releases of AnnotationsX from a custom repository. The procedure of doing so in Maven will be outlined below - you should be able to repeat this steps for your respective build-system as well.

First off you will want to add the following repository to your `<repositories>` list inside your pom.xml:
```xml
<repositories>
    <repository>
        <id>acquized-repo</id>
        <url>http://repo.acquized.pw/content/repositories/snapshots/</url>
    </repository>
</repositories>
```

After you have done so, just import the latest version. Make sure to set the `<scope>` property of the dependency to `compile` so that other plugins such as Maven's shade plugin will copy the entire API into your custom plugin .JAR-file. Not doing this could easily screw up the Installation Processor for end-users.
```xml
<dependencies>
    <dependency>
        <dependency>
            <groupId>cc.acquized</groupId>
            <artifactId>annotationsx-api</artifactId>
            <version>2.0.0-SNAPSHOT</version>
            <scope>compile</scope>
        </dependency>
    </dependency>
</dependencies>
```
That's it already! Due to the fact that the API includes all Sub-Components you do not need to import it manually.

## Non-Maven Users
If you are not using Maven as your build-system you will have to manually download the .JAR-file from the Spigot Page. After that, just add the according .JAR-file to your project's Build-/Classpath and you should be ready to take off! Please ensure, that you do copy the contents of the downloaded .JAR-file into your plugin's own .JAR-file as not doing this could easily screw up the Installation Processor for end-users.
