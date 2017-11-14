**Problem**<br />
`Presenter.getViewState()` always is null.<br />
<br>
**Solution**<br>
Check your Presenter is annotated with `@InjectViewState`. If you don't want this annotation, then set ViewState manually using `MvpPresenter<View extends MvpView>.setViewState(MvpViewState<View>)`.<br>


***

**Problem** <br>Presenter annotated `@InjectPresenter` is always null.<br>
<br>**Solution**<br>
* Check Presenter has public default constructor<br>
* Check Annotation Processor is enabled 
* Check you use the same method for **all** annotation processors. In build.gradle file should be only one of words: `annotationProcessor`, `apt`, `kapt`  
* Check class, that contains it's field, calls `MvpDelegate` methods. `MvpDelegate.onCreate(Bundle)` is required for presenter injection. (Or it can be inherited from MvpFragment or MvpActivity)

***

**Problem**<br>Executing gradlew assembleDebug will fail if android-apt version is 1.8 (most recent for now)<br>
<br>**Solution**<br>android-apt 1.8 needs in JDK 1.8. You can tell gradlew to use specific version of JDK by setting it up in gradle.properties or by adding parameter to the terminal command like:
`gradlew -Dorg.gradle.java.home="path_to_jdk_home" assembleDebug `<br><br>

***

**Problem** <br>Gradle log warning: `Warning:Ignoring Android API artifact com.google.android:android:4.0.1.2 for debug`<br>
<br>**Solution**<br>
Exclude `com.google.android` from dependency:
```
compile ('com.arello-mobile:moxy:0.5.4'){
    exclude group: 'com.google.android'
}
compile ('com.arello-mobile:moxy-android:0.5.4'){
    exclude group: 'com.google.android'
}
apt 'com.arello-mobile:moxy-compiler:0.5.4'
```

***

**Problem** <br>Need to use `@InjectPresenter` inside `ViewHolder` of `RecyclerView`<br>
<br>**Solution**<br>
See [these gist](https://gist.github.com/senneco/ef2910a5b53aacdb053ebca21b10ef77)

***

**Problem** <br>Perfect tips for processing getMapAsync() callback in MapFragment

<br>**Solution**<br>
https://gist.github.com/terrakok/cd080a6a0213ef7430bdd72ebe92c9ef

***

**Problem** <br>Is it possible to inject presenter using Dagger instead of @InjectPresenter?

<br>**Solution**<br>
https://github.com/Arello-Mobile/Moxy/issues/100

***

**Problem** <br>I'm using `kotlin`, `kapt` and `plugin: 'kotlin-kapt'`. And sometimes I see some like this:
```
Error:(19, 140) error: cannot find symbol class MainActivity$$PresentersBinder
Error:Execution failed for task ':sample-kotlin:compileDebugJavaWithJavac'.
> Compilation failed; see the compiler error output for details.
```

<br>**Solution**<br>
This is known kapt/gradle issue: https://youtrack.jetbrains.com/issue/KT-20341 . And there is some quick fix:
```
android {
    compileOptions {
        incremental = false 
    }
}
```