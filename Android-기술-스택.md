# 🏗 Android SDK & 빌드 환경

<details> <summary> minSdk 27 </summary>

- 최소 지원 버전 `API 27 (Android 8.1 Oreo)`.
- 최신 Android 기능을 활용하면서도 비교적 넓은 기기 호환성 유지.

</details>

<details> <summary> targetSdk 35 </summary>

- **최신 Google Play 정책 및 보안 적용**  
  - `targetSdkVersion 35`로 최신 Android 14(API 35) 정책 반영.
  - **Foreground Service 제한 강화** → `WorkManager` 활용 권장.

- **동적 코드 로드 제한 강화**  
  - `Context#registerReceiver()` 개선 → 보안 및 앱 안정성 향상.

</details>

<details> <summary> compileSdk 35 </summary>

- 최신 Android 기능 및 API 활용 가능.  
- `Material3`, `Jetpack Compose`, `Navigation Component` 등의 최신 기능 지원.  
- 최신 JVM 환경(JDK 17)과 Gradle 빌드 시스템과의 완벽한 호환성 보장.

</details>

<details> <summary> JVM Target: Java 17 </summary>

- **최적화된 가비지 컬렉션(GC) 및 JIT 컴파일 성능 향상**.  
- **Gradle 8+ 및 Kotlin 최신 버전과의 호환성 보장**.  
- **Kotlin 코루틴 및 Flow와의 최적화된 실행 환경 제공**.

</details>

---

# 📝 Language & 아키텍처

<details> <summary> Kotlin </summary>

- **공식적인 Android 개발 언어**.  
- **Null Safety, Coroutine, DSL 지원**으로 안정적이고 간결한 코드 작성 가능.  
- **Jetpack 및 Compose는 Kotlin-first**.

</details>

<details> <summary> UI: Jetpack Compose </summary>

- **Declarative UI 방식**을 활용하여 직관적인 UI 코드 작성 가능.  
- **Compose Compiler 최적화 (`enableStrongSkippingMode = true`)**.  
- **Material3 디자인 시스템 적용**.

</details>

<details> <summary> MVI (Model-View-Intent) 로 개선 중 </summary>

- **단방향 데이터 흐름(Unidirectional Data Flow) 적용**  
  - **Intent → ViewModel → State → View** 순서로 명확한 데이터 흐름 관리.
  - **UI와 비즈니스 로직의 분리**로 유지보수성 향상.

- **State-driven UI**  
  - `State` 기반으로 UI를 그리므로 **예측 가능한 UI 동작 보장**.
  - Jetpack Compose의 **`collectAsState()`를 활용하여 UI 갱신**.

- **Side Effects 처리**  
  - `SideEffect`를 활용하여 **네비게이션, 스낵바 메시지 등 일회성 이벤트 처리**.
  - `collectLatest`를 사용하여 최신 SideEffect만 적용.

- **ViewModel과 Coroutines 활용**  
  - `Flow` 기반의 `StateFlow`로 UI 상태를 관리.
  - `viewModelScope.launch {}`를 활용한 비동기 데이터 처리.

</details>
---

# 📚 주요 라이브러리

## ✅ Jetpack 라이브러리

<details> <summary> Lifecycle </summary>

- **LifecycleScope를 활용하여 Lifecycle-aware한 코루틴 실행 가능**.

</details>

<details> <summary> Navigation Component </summary>

- **Jetpack Navigation을 활용한 화면 전환 관리**.  
- **Compose Navigation API 적용**.

</details>

<details> <summary> DataStore </summary>

- **SharedPreferences 대비 비동기 및 데이터 일관성 개선**.  
- **Proto DataStore 지원 → 타입 안전한 데이터 저장 가능**.

</details>

<details> <summary> ViewPager2 </summary>

- `RecyclerView` 기반으로 동작하여 **메모리 효율성과 성능 향상**.  
- **수직 및 수평 스와이프 지원**.

</details>

<details> <summary> Splash Screen API </summary>

- Android 12(API 31) 이상에서 공식 지원하는 **기본 스플래시 화면 API**.  
- **맞춤형 애니메이션 및 로고 페이드 효과 제공**.

</details>

## ✅ 네트워크

- **Retrofit** (네트워크 통신)  
- **OkHttp** (인터셉터 지원)  
- **MockWebServer** (테스트 환경에서 API Mocking)

## ✅ JSON 직렬화

<details> <summary> Kotlin Serialization </summary>

- **Reflection 없이 컴파일 타임에 직렬화 코드 생성**.  
- **Gson 대비 빠르고 Moshi보다 간결한 API 제공**.  
- **Coroutine 및 Flow와 최적의 호환성 제공**.

</details>

## ✅ 이미지 로딩

- **Coil** (Jetpack Compose 최적화된 이미지 로딩 라이브러리)

---

# 🚀 비동기 처리

<details> <summary> Kotlin Coroutines </summary>

- **비동기 코드의 가독성 및 유지보수성 향상**.  
- **Jetpack 라이브러리와 강력한 호환성 (LifecycleScope, ViewModelScope 등)**.

</details>

<details> <summary> Flow API </summary>

- **RxJava 대비 가벼운 메모리 사용량 및 간결한 API**.  
- **Room, Repository 패턴과 자연스럽게 결합 가능**.

</details>

---

# 🔍 테스트

- **JUnit5 (`libs.plugins.android.junit5`)**
  - **유연한 테스트 작성 지원 (Nested, ParameterizedTest 등)**.  
  - **병렬 실행 지원 → 테스트 속도 최적화**.

- **Kotest**
  - **BDD 스타일 테스트 지원** (`should`, `when`, `then` 등의 직관적인 문법 제공).  
  - **강력한 Matcher (`shouldBe`, `shouldNotBe`) 제공**.

- **Mockk**
  - **Kotlin 친화적인 Mocking 라이브러리**.  
  - **코루틴 및 suspend function 지원**.

- **Espresso**
  - **UI 테스트 자동화** → View 인터랙션 검증 가능.  
  - **IdlingResource 지원 → 비동기 UI 테스트 안정성 보장**.

- **Robolectric**
  - **로컬 JVM에서 UI 테스트 실행 가능**.  
  - **안드로이드 API를 모의하여 빠른 테스트 환경 제공**.

---

# 🚀 프로젝트 특징

- **싱글 모듈 프로젝트**  
  - 다중 모듈이 아닌 **단일 모듈 구조**로 구성.  
  - `app` 모듈 하나에서 모든 기능을 관리.

- **Ktlint 적용**  
  - 코드 스타일 일관성을 유지하기 위해 **ktlint 적용**.

---