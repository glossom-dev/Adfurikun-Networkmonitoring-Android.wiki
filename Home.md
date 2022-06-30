## Network Monitoringについて

Network Monitoringモジュールはアドフリくんで使っているアドネットワークの通信内容をモニターリングして通信のResponse Time, Request Sizeなどを監視して負荷が高いアドネットワークに対して適切な対応が出来るライブラリーです。

## 導入手順

### Plugin導入

*x.y.zは実際のバージョンへ書き替えてください*

```Java
    // 設定箇所root/build.gradle
    buildscript {
        repositories {
            maven { url 'https://github.com/glossom-dev/Adfurikun-Networkmonitoring-Android/raw/main' }
        }

        dependencies {
            classpath 'jp.adfully:networkmonitoring-plugin:x.y.z'
        }
    }
```

```Java
    // 設定箇所root/app/build.gradle
    apply plugin: 'jp.adfully.adfnetworkmonitoring-plugin'
```

### SDK導入

*x.y.zは実際のバージョンへ書き替えてください*

```Java
    // 設定箇所root/build.gradle
    allprojects {
        repositories {
            maven { url 'https://github.com/glossom-dev/Adfurikun-Networkmonitoring-Android/raw/main' }
        }
    }
```

```Java
    // 設定箇所root/app/build.gradle
    android {
        ...
        packagingOptions {
            exclude 'META-INF/*.kotlin_module'
        }
    }
    dependencies {
        implementation 'jp.adfully:networkmonitoring-sdk:x.y.z'
    }
```

### Proguardの設定

proguard-rules.proに以下の内容を追加します。

```
-keep class jp.co.glossom.adfnetworkmonitoring.** { *; }
-dontwarn jp.co.glossom.adfnetworkmonitoring.**
```