Here are some findings from the upgrade initiative, in order of appearance :-)

## 2017-12-29
### Does not compile using Java 9.
Does not compile per default using Java 9. This seems to be caused JAXB files not being present in the java.se module but rather in the java.ee module, which is not loaded by default: https://stackoverflow.com/questions/43574426/how-to-resolve-java-lang-noclassdeffounderror-javax-xml-bind-jaxbexception-in-j

Solutions for now: use Java 1.8.