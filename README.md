Simple Java example with a tiny self-contained test runner.

Files:
- HelloWorld.java  : contains greet(name) and add(a,b) plus a main() that prints "Hello, World!"
- HelloWorldTest.java : simple main-based test runner that calls HelloWorld methods and prints PASS/FAIL summary.

How to compile & run (PowerShell / Windows):

# Compile both files
javac HelloWorld.java HelloWorldTest.java

# Run the main example (prints greeting)
java HelloWorld

# Run the test runner (exits 0 on success, 1 on failure)
java HelloWorldTest

Notes:
- These examples are intentionally dependency-free to keep setup minimal.
- If `javac` is not found, install a JDK and ensure JAVA_HOME and PATH are set to include the JDK's bin directory.
