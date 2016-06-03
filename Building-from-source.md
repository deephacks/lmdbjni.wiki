### Debian and variants (e.g., ubuntu)

```bash 
$ sudo apt-get update
$ sudo apt-get install build-essential automake1.10 libtool
$ git clone https://github.com/deephacks/lmdbjni
$ cd lmdbjni && mvn clean install -P linux64
```

### Windows

1. Download and install the free [Microsoft Windows SDK](http://www.microsoft.com/downloads/details.aspx?FamilyID=c17ba869-9671-4330-a63e-1fd44e0e2505), which includes headers, libraries and build tools needed to compile the JNI library. 
2. Copy lmdjni-win64/headers/*.h to $JAVA_HOME/include
3. Run a CMD shell as Administrator from the start menu under > All programs > Windows SDK 7.0 > CMD shell.
4. Check that ```vcbuild``` exist by typing ```vcbuild```
5. Build the win64 jar from lmdbjni root dir ```mvn -P win64 install``` (failing tests can be skipped using ```-DskipTests```)

Verified to work on Windows 7 Home Premium SP1 on VirtualBox 4.3.18.

### Android

1. Download and install [Android NDK](https://developer.android.com/tools/sdk/ndk/index.html).
2. export NDK environment variable to where it was installed.
3. Build the android jar from lmdbjni root dir ```mvn -P android install```
4. Optionally modify [agcc](https://github.com/deephacks/lmdbjni/blob/master/lmdbjni/src/main/native-package/agcc) to platform of choice.


