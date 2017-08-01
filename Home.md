Welcome to the mvp-manage wiki!
> root build.gradle
<pre>
allprojects {
    repositories {
        jcenter()
        maven { url 'https://jitpack.io' }
    }
}
</pre>
> app build.gradle
<pre>
dependencies {
    compile 'com.github.oxsource:mvp:1.0.0'
    annotationProcessor 'com.github.oxsource:mvp-compiler:1.0.3'
}
</pre>