If you want to try **the latest server** (built from master branch) or **your contribution** (built from your fork/branch) in Eclipse standalone, please proceed with the following step-by-step guide.

## How to install local build of Apache Camel LSP into Eclipse IDE
1. Install Eclipse IDE for Enterprise Java Developers from https://www.eclipse.org/downloads/packages/
1. Clone camel-language-server repository `git clone https://github.com/camel-tooling/camel-language-server.git`
1. Clone camel-lsp-client-eclipse repository `git clone https://github.com/camel-tooling/camel-lsp-client-eclipse.git`
1. Build camel-language-server --> `mvn clean package`
1. Build camel-lsp-client-eclipse --> `mvn clean package`
1. Run Eclipse IDE
1. **Install Camel LSP Client for Eclipse**
    1. Open _Install_ dialog via _Help --> Install New Software..._ and click on _Add..._ button
    1. Click on _Local..._ and locate the fresh build of Camel LSP Client for Eclipse on your local system
    1. Select _Tooling for Apache Camel_ and click on _Next_ button_
    1. Click _Next_ button and accept the terms of license agreement
    1. Click _Finish_ button
    1. Ignore security warning about unsigned software and click _Install anyway_
    1. Restart IDE to load the Tooling for Apache Camel
1. **Replace the Apache Camel LSP server inside the plugin with the one you built in step 4**
    1. you will find the build of Apache Camel LSP server in `camel-language-server/target/camel-lsp-server-X.Y.Z-SNAPSHOT.jar`
    1. you will find the jar with Apache Camel LSP server in Eclipse installation `eclipse/plugins/com.github.camel-tooling.eclipse.client_1.0.0.201901101540/libs/camel-lsp-server-1.0.0-SNAPSHOT.jar`

Now your build of Tooling for Apache Camel is installed into Eclipse IDE. Let the fun begin ;-)