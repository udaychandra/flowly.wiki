Welcome to the flowly!

Running vert.x verticles as fat jars:
* Create a shadow jar (fat jar). For example to run auth server:
`../gradlew clean shadowJar`
* Execute the jar:
`java -jar build/libs/auth-0.1.0-fat.jar -conf /DevOps/flowly/runtime/conf.json`

Note: Ensure that you create "/DevOps/flowly/runtime" and have copied conf.json and keystore.jceks