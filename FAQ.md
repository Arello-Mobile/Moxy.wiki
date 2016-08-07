**Problem**<br>Executing gradlew assembleDebug will fail if android-apt version is 1.8 (most recent for now)<br>
<br>**Solution**<br>android-apt 1.8 needs in JDK 1.8. You can tell gradlew to use specific version of JDK by setting it up in gradle.properties or by adding parameter to the terminal command like:
`gradlew -Dorg.gradle.java.home="path_to_jdk_home" assembleDebug `<br><br>



***


**Problem** <br>Presenter annotated `@InjectPresenter` is always null.<br>
<br>**Solution**<br>
Check list below
* You Application extends _MvpApplcation_ or invokes `MvpFacade.init()` at its `onCreate` method
* Your Application is added at `AndroidManifest.xml`
