### 카드 UI 추가
---
#### 유의 사항

이 기능을 사용하기 위해선 다음과 같은 설정을 미리 해두어야 합니다.

- material3 종속성 추가 <br/>
`build.gradle.kts` (모듈) 에서 다음과 같이 추가해 주세요.

```kotlin
dependencies {
    implementation("androidx.compose.material3:material3:1.2.1")
    implementation("androidx.compose.material3:material3-window-size-class:1.2.1")
    implementation("androidx.compose.material3:material3-adaptive-navigation-suite:1.0.0-alpha05")
}
```
그 후에 `AndroidManifest.xml`에서 `<application>` 속성, `<activity>` 속성에 `android:theme` 속성을 추가하세요.

```kotlin
    <application
        android:allowBackup="true"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        ...
        android:theme="@style/Theme.Material3.Light">
        <activity
            .....
            android:theme="@style/Theme.Material3.Light.NoActionBar"
            .....>
            .....
        </activity>
    </application>
```

#### 카드 UI

