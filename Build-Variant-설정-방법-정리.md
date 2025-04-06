# Build Variants

### Build Variants

- Build Variants를 사용하여 단일 프로젝트에서 다양한 버전의 앱을 빌드할 수 있다.
    - 예를 들어 Build Variants를 사용하여 콘텐츠가 제한적인 무료 버전 앱과, 콘텐츠가 더 풍부한 유료 버전의 앱을 하나의 프로젝트에서 빌드할 수 있다.
- Build Varaints는 Gradle에 설정된 `Build type`과 `Product flavor`를 조합하여 만들어지며, 특정 버전에 포함된 세팅 값 및 리소스 등이 달라질 수 있게 만들 수 있다.

### Build Type 설정

Build Type은 모듈 수준의 Gradle 파일의 android 블록 내에서 생성하고 설정할 수 있다.

기본적으로 새로운 모듈을 만들면, 디버그 빌드 타입이 빌드 구성 파일에 표시되지 않더라도 debug와 release 빌드 타입이 기본적으로 설정되어 있다. 이는 안드로이드 스튜디오에서 기본적으로 설정된 [debuggable true](https://developer.android.com/guide/topics/manifest/application-element?hl=ko#debug)로 빌드 타입을 구성한다.

만약 내가 staging 이라는 빌드 타입을 추가하고 싶다면, 모듈 수준의 Gradle 파일에 다음과 같이 작성하면 된다.

```kotlin
android {
    defaultConfig {
        manifestPlaceholders["hostName"] = "www.example.com"
        ...
    }
    buildTypes {
        getByName("release") {
            isMinifyEnabled = true
            proguardFiles(getDefaultProguardFile("proguard-android.txt"), "proguard-rules.pro")
        }

        getByName("debug") {
            applicationIdSuffix = ".debug"
            isDebuggable = true
        }

        **create("staging") {
            initWith(getByName("debug"))** // Debug 빌드 프로퍼티로 초기화한다
            **manifestPlaceholders["hostName"] = "internal.example.com"** // ****manifestPlaceholders["hostName"]와 applicationIdSuffix 값만 변경한다
            **applicationIdSuffix = ".debugStaging"
        }**
    }
}
```

**결과**

![image](https://github.com/user-attachments/assets/86752f39-f8d2-4ecd-b993-bad4fc30443e)

### Product flavors 설정

Product Flavor을 만드는 것은 build type을 만드는 것과 유사하다. Build Type을 설정할 때와 같이 android 블록 안에 `productFlavors` 블록을 추가하고 원하는 설정을 포함하면 된다.

다음 코드에서는 ‘version’이라는 버전 차원을 생성하고 ‘demo’와 ‘full’이라는 제품 버전을 추가하였다.

```kotlin
android {
    ...
    defaultConfig {...}
    buildTypes {
        getByName("debug"){...}
        getByName("release"){...}
    }
    // 한 개의 버전 차원 추가
    flavorDimensions += "version"
    productFlavors {
        create("demo") {
            // 각 product flagor에 'version' 이라는 차원을 설정해주었다.
            dimension = "version"
            applicationIdSuffix = ".demo"
            versionNameSuffix = "-demo"
        }
        create("full") {
            dimension = "version"
            applicationIdSuffix = ".full"
            versionNameSuffix = "-full"
        }
    }
}

```

**결과**

![image](https://github.com/user-attachments/assets/4a1decdb-4a93-48a6-b10e-f4209216e53e)

Gradle은 build type과 product flavor에 따라 자동으로 build variant를 생성하고, `<product-flavor><Build-Type>`에 따라 빌드 변형의 이름을 지정한다.

해당 예시에서는 ‘debug’, ‘release’, ‘staging’ 라는 세 가지의 빌드 타입을 만들었고, ‘demo’와 ‘full’이라는 product flavor을 만들었으므로 위 사진과 같이 build variant가 생성되었다.

### demension

위의 예시에서는 ‘version’ 이라는 이름의 demension 한 개만 지정을 해주었지만, 다른 demension이 추가되면 어떻게 될까?

아래와 같이 ‘language’를 추가한다고 해보자.

```kotlin
flavorDimensions += "langauge"
productFlavors {
    create("korea") {
        dimension = "langauge"
        ...
    }
    create("english") {
        dimension = "langauge"
	      ...
    }
}
```

그 결과 아래와 같이 총 12개의 build variant가 만들어진다.

![image](https://github.com/user-attachments/assets/7493c659-4ad4-42bf-a1ea-f8b507098acd)

### Build Variant에 따른 Application ID 설정

플레이 스토어에 다양한 앱 버전이 별도의 등록 정보를 갖추도록 하려면 Application ID가 서로 다른 별개의 Build Variant를 만들어야 한다.

각 build variant를 별도의 제품 버전으로 정의하기 위해서는 `productFlavors` 블록과 `builtTypes` 블록 내부에서 `applicationId` 속성을 재정의 하거나 `applicationSuffix`를 사용하여Application ID에 세그먼트를 추가할 수 있다.

```kotlin
android {
    defaultConfig {
        applicationId = "com.example.myapp"
    }
    productFlavors {
        create("free") {
            applicationIdSuffix = ".free"
        }
        create("pro") {
            applicationIdSuffix = ".pro"
        }
    }
    buildTypes {
        getByName("debug") {
            applicationIdSuffix = ".debug"
        }
    }
}
```

이때 Google에서는 제품 버전 뒤에 빌드 타입 설정 값을 적용하므로 ‘free debug’ 빌드 버전에서의 Application ID는 ‘com.example.myapp.free.debug’ 이 된다.

### Source Set 생성

기본적으로 안드로이드 스튜디오에서는 모든 build varaint가 공유하는 `main/` 소스 세트를 만든다. 그러나 특정 build type이나 product flavor에서만 컴파일하고 패키징하는 파일을 제어하기 위해 새로운 소스 세트를 생성할 수 있다.

Gradle은 소스 세트 파일과 디렉터리가 `main/` 소스 세트와 유사하게 특정 방식으로 구성되기를 기대한다. 예를 들어 ‘debug’ 빌드 유형 전용의 파일이 `src/debug/kotlin/` 또는 `src/debug/java/` 디렉터리에 있을 것으로 예상한다.

![image](https://github.com/user-attachments/assets/0ff5de83-e39d-4f86-8ea4-2a84f4299ff1)

새로운 build variant를 생성할 때, 안드로이드 스튜디오는 소스 세트 디렉터리를 자동으로 생성하지 않지만, 유용한 기능을 제공한다.

![image](https://github.com/user-attachments/assets/7ee5d388-390c-44fb-b8c9-62818cccc4c9)

src 디렉터리를 우클릭한 후, New > Directory를 선택하면, 

![image](https://github.com/user-attachments/assets/223e51cb-e441-4f5c-aa8f-480eb9b0a0bb)

Gradle Source Sets에 있는 메뉴에서 Build Varaint에 따른 여러 가지 디렉터리를 제공한다.

Gradle이 예상하고 있는 소스 세트 파일 구조가 아니라, 다른 Build Variant 소스 세트 파일을 사용하거나, 커스텀한 경로의 소스 세트 파일을 사용하고 싶은 경우에는 `sourceSets`를 블록을 사용하면 된다.

`sourceSets` 블록은 `android` 블록 내에 있어야 하며, Gradle이 각 소스 세트 구성요소의 파일을 찾을 수 있는 모듈 수준의 `build.gradle.kts` 파일에 상대 경로를 써주기만 하면 된다.

다음은 main 소스 세트의 디렉터리를 `app/other/`로 변경하고, androidTest 소스 세트의 루트 디렉터리를 변경하는 코드이다.

```kotlin
android {
  ...
  sourceSets.getByName("main") {
    java.setSrcDirs(listOf("other/java"))

    // 여러 개의 디렉터리가 있는 경우 List로 쓰면 되는데, 리스트 안에 디렉터리 우선순위가 같으므로 에러가 날 수도 있음.
    res.setSrcDirs(listOf("other/res1", "other/res2"))
    
    manifest.srcFile("other/AndroidManifest.xml")
    ...
  }

  sourceSets.getByName("androidTest") {
      setRoot("src/tests")
      ...
  }
}
```

### 참고
- https://developer.android.com/build/build-variants