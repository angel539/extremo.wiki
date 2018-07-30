Next, we show the different ways to install Extremo. Our plugin is bundled as an Eclipse plugin available as an update site. In addition, a maven artifact is available on maven central in order to extend the tool with a new query or integration mechanism.

## System Requirements

* [Java version 1.8](https://www.java.com/es/download/)
* [Eclipse Mars 2.0 (v4.5.2)](http://www.eclipse.org/downloads/packages/release/Mars/2)
* [EMF 2.12](http://download.eclipse.org/modeling/emf/emf/builds/release/2.12/index.html)
* [NeoEMF 1.0.2](http://www.atlanmod.org/NeoEMF/releases/latest/plugin/)

## Eclipse Update Site

Extremo is bundled in an update site to facilitate its integration with the Eclipse IDE. To install Extremo go to "Help > Install new software" and add (label 1) the update site repository into the "Work with" text field with the following location (label 2):

`http://angel539.github.io/extremo/update-site/`

![Installation1](http://angel539.github.io/extremo/update-site/images/1.png)

Select the "list of features" and continue with the installation process until the end (label 3):

![Installation2](http://angel539.github.io/extremo/update-site/images/2.png)

## Maven Installation

In order to integrate Extremo in a maven-based application and use the latest artifact available on maven central add the following dependency in your pom file:

**Currently on [SNAPSHOTS](https://oss.sonatype.org/content/repositories/snapshots/io/github/angel539/extremo/). Validating for RELEASE.**

This integration has been possible thanks to awesome tutorials and references such as: [Eclipse CBI](http://www.eclipse.org/community/eclipse_newsletter/2013/august/article3.php), [Apache Maven](https://maven.apache.org/install.html), [the OSSRH Guide](https://central.sonatype.org/pages/ossrh-guide.html) and [others](https://blog.sonatype.com/2010/11/what-to-do-when-nexus-returns-401/).

More: [Basic example of a POM](https://github.com/simpligility/ossrh-demo)







