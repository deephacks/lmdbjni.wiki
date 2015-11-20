### Publish javadoc

Use [Osstrich](https://publicobject.com/2015/11/14/publishing-javadoc-for-github-projects)

```mvn exec:java -Dexec.mainClass=com.squareup.osstrich.JavadocPublisher -Dexec.args="temp git@github.com:deephacks/lmdbjni.git org.deephacks.lmdbjni lmdbjni 0.4.4"```