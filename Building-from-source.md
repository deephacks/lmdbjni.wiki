### Debian

```bash 
$ sudo apt-get install build-essential automake1.10 libtool
$ sudo apt-get update
$ git clone https://github.com/deephacks/lmdbjni
$ cd lmdbjni && mvn clean install -P linux64
```

### Windows

1. Download and install the free [Microsoft Windows SDK](http://www.microsoft.com/downloads/details.aspx?FamilyID=c17ba869-9671-4330-a63e-1fd44e0e2505), which includes headers, libraries and build tools needed to compile the JNI library. 
2. Copy lmdjni-win64/headers/*.h to $JAVA_HOME/include
3. Run a CMD shell as Administrator from the start menu under > All programs > Windows SDK 7.0 > CMD shell.
4. Check that ```vcbuild``` exist by typing ```vcbuild```
5. Build the win64 jar from lmdbjni root dir ```mvn -P win64 install``` (failing tests can be skipped using ```-DskipTests```)



