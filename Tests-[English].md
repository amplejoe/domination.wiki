# Ant

Tests can be started using the following command in any terminal (with JAVA_HOME set to a JDK):

```ant clean test```

# Eclipse (All)

In Eclipse, one can start the tests if their source folder (`test/junit`) is added as a source path.

1. Right click on the `test/junit` folder in the *Package Explorer*
2. Choose *Build Path* -> *Use as Source Folder*

Then, to start all tests:

1. Right click on the `test/junit` folder
2. Choose *Run As* -> *JUnit Test*

# Eclipse (Single)

To start a specific test:

1. Go to the Java class (i.e. net.yura.domination.engine.core.RiskGameTest)
2. Choose *Run As* -> *JUnit Test*
