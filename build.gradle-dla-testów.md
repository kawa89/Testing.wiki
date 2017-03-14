### Testy jednostkowe - Mockito i Robolectric
```
dependencies {
    ...
    testCompile 'junit:junit:4.12'
    testCompile "org.robolectric:robolectric:3.3"
    testCompile group: 'org.hamcrest', name: 'hamcrest-all', version: '1.3'
    testCompile group: 'org.mockito', name: 'mockito-core', version: '2.7.13'
}
```

### Testy instrumentacyjne - Robotium i Espresso
```
dependencies {
    ...
    androidTestCompile 'junit:junit:4.12'
    androidTestCompile('com.android.support.test:rules:0.5', {
        exclude group: 'com.android.support', module: 'support-annotations'
    })
    androidTestCompile('com.android.support.test.espresso:espresso-core:2.2.2', {
        exclude group: 'com.android.support', module: 'support-annotations'
    })
    androidTestCompile('com.android.support.test.espresso:espresso-intents:2.2.2', {
        exclude group: 'com.android.support', module: 'support-annotations'
    })
    androidTestCompile('com.android.support.test.espresso:espresso-contrib:2.2.2') {
        exclude module: 'support-annotations'
        exclude module: 'support-v4'
        exclude module: 'support-v13'
        exclude module: 'recyclerview-v7'
        exclude module: 'design'
    }
    androidTestCompile 'com.jayway.android.robotium:robotium-solo:5.6.0'
}
```