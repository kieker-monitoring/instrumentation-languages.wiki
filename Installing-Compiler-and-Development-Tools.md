We provide an update site for an Eclipse plug-in comprising editors and built-in compilers. If you want to use the compiler also in a command line context, we provide also a command line compiler.

**Resources**
+ [Command line compiler (release)](https://build.se.informatik.uni-kiel.de/jenkins/view/Kieker/job/Kieker-IRL-Release/lastSuccessfulBuild/artifact/irl-compiler.tar.gz)
+ [Command line compiler (nightly)](https://build.se.informatik.uni-kiel.de/jenkins/view/Kieker/job/Kieker-Instrumentation-Record-Language/lastSuccessfulBuild/artifact/irl-compiler.tar.gz)
+ [Eclipse update site (release 1.2)](http://build.se.informatik.uni-kiel.de/eus/mdm/release/1.2/)
+ [Eclipse update site (nightly)](http://build.se.informatik.uni-kiel.de/eus/mdm/snapshot/)

**Installing in Eclipse**
+ In Eclipse click on Help > Install New Software ...
+ In the Install dialog click on the Add... button on the right

+ Copy the update site URL (preferably the release version) to the location field and give a useful name to the name field, e.g., instrumentation language. Finally, press Ok
+ Select the Kieker IRL SDK Feature for the record language
+ And complete the installation

**Getting the command line compiler**
+ Download the package
+ Extract the tar file
+ Now you can run the irl-compiler.sh script. It will give you a detailed usage info when run without parameters.

