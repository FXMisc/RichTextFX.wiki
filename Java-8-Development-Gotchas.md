With Java 8 in early access, there are a few oddities that you might encounter when contributing to the project.

**Note: This applies only if you work with CodeArea sources. If you only use the pre-built JARs, you can ignore this page.**

* If you are using Eclipse, you'll need to add [support for Java 8](http://wiki.eclipse.org/JDT/Eclipse_Java_8_Support_%28BETA%29). Even if you do, Eclipse's Java 8 support does not support defender methods (using `default` in interface definitions). This makes building the project a little tricky. If you modify a file that has defender methods in it, you'll need to build the project using ant. Then you can go back to editing and running the project from eclipse. If you happen to clean the project from eclipse, you'll need to rebuild it using ant to bypass having eclipse flag the defender methods as syntax errors.

* You may get error saying parts of JavaFX area not accessible. To solve this problem, make `com/sun/javafx/**` and `javafx/**` accessible. You can do this by selecting JRE System Library [JavaSE 1.8] from your build path. Select Access Rules > Edit. Then choose Add to add a rule. Make each of the paths accessible.