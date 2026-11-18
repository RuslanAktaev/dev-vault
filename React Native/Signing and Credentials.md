---
tags: [react-native]
related: ["[[Deep Links]]", "[[Ключи, подписи и сертификаты]]"]
---
# Signing and Credentials

📖 [EAS: App credentials](https://docs.expo.dev/app-signing/app-credentials/) · [Managed credentials](https://docs.expo.dev/app-signing/managed-credentials/)

Сертификаты и ключи, без которых приложение нельзя собрать и опубликовать: Android, iOS и то, как этим управляет **EAS** (Expo Application Services).

## Основа

Подпись строится на паре ключей: приватный подписывает, публичный в сертификате проверяет. Что такое пара, подпись, сертификат, CSR и где всё это хранится (keystore, Keychain, `.p12`, `.pem`), разобрано в [[Ключи, подписи и сертификаты]]. Ниже только то, что специфично для платформ.

На Android сертификат **самоподписанный**: удостоверяющего центра нет, важно только, что ключ тот же, что и в прошлой версии. На iOS сертификат подписывает Apple, поэтому цепочка доходит до Apple Root CA.

Ключ и сертификат создаются один раз и годами лежат в хранилище. Подпись делается заново при каждой сборке: содержимое другое, значит и подпись другая. Сертификат при этом копируется в каждую сборку тот же.

## Android

📖 [Android: Sign your app](https://developer.android.com/studio/publish/app-signing) · [Play App Signing](https://developer.android.com/studio/publish/app-signing#app-signing-google-play) · [EAS: Android credentials](https://docs.expo.dev/app-signing/app-credentials/#android)

Публиковать можно и как `.apk` напрямую, но обычно — через Google Play (нужен аккаунт в Play Console).

### Ключи

📖 [Certificates and keystores](https://developer.android.com/studio/publish/app-signing#certificates-keystores)

| Ключ | Что подписывает | Кто создаёт | Где лежит | Срок |
|---|---|---|---|---|
| **Debug key** | локальные сборки | Gradle при первой сборке или готовый файл из шаблона RN/Expo | `~/.android/debug.keystore`, в RN-проекте — `android/app/debug.keystore` | 30 лет |
| **Upload key** | AAB для Play и все сборки EAS, включая тестовые APK и development build | разработчик (`keytool`) или EAS при первом `eas build`, по одному на приложение | EAS / локальный keystore | задаётся при создании (Google советует от 25 лет) |
| **App signing key** | APK, которые пользователи ставят из Play | по умолчанию Google при первом релизе; можно загрузить свой | только у Google; разработчику видны отпечатки SHA-1/SHA-256 в Play Console → Release → Setup → App integrity | на всю жизнь приложения |

**Правило:** все три сертификата устроены одинаково, самоподписанные. Различаются только тем, у кого ключ и какие сборки он подписывает. App signing key разработчик никогда не видит.

### Откуда берутся ключи

📖 [Generate an upload key](https://developer.android.com/studio/publish/app-signing#generate-key) · [Debug mode](https://developer.android.com/studio/publish/app-signing#debug-mode)

Ключи на Android никто не выдаёт: пару генерирует тот, кто будет подписывать. Она хранится в **keystore** (`.jks` / `.keystore`). Это файл-контейнер под паролем, и отдельно от него ключа нет:

```
upload.keystore                  ← файл, пароль хранилища
└── запись с alias "upload"      ← свой пароль ключа
    ├── приватный ключ
    └── сертификат: публичный ключ этой же пары + владелец + срок,
                    подписан этим же приватным ключом (самоподписанный)
```

`keytool -genkeypair` создаёт всю запись разом: пару и сертификат к ней. Отсюда и названия: в upload keystore лежит **upload certificate**, а у Google — **app signing certificate**.

- **Debug key.** Пароли стандартные (`android`, alias `androiddebugkey`), так что он не секрет. Play такие сборки не принимает.
  - Обычный Android-проект: Android Studio / Gradle создаёт `~/.android/debug.keystore` при первой debug-сборке. Один на машину, общий для всех проектов; удалишь — пересоздастся.
  - React Native и Expo (`prebuild`): готовый `android/app/debug.keystore` лежит в шаблоне и коммитится. Ничего не генерируется, файл одинаковый у всех проектов из шаблона.
- **Upload key** создаётся одним из двух способов:
  - сами, командой из JDK. Она спросит пароль и данные для сертификата; путь, пароли и alias потом передают в Gradle (`signingConfigs`) или в EAS:
    ```bash
    keytool -genkeypair -v -storetype PKCS12 -keystore upload.keystore \
      -alias upload -keyalg RSA -keysize 2048 -validity 10000
    ```
  - через EAS: при первом `eas build -p android` EAS предлагает сгенерировать keystore и хранит его у себя. Скачать с паролями: `eas credentials` → Android → `credentials.json` → Download.
- **App signing key** при первом релизе по умолчанию генерирует Google («Google is protecting your app signing key»), и он не покидает Google. Свой загружают, если приложение уже публиковалось им до Play App Signing.

### Какая сборка чем подписана

📖 [Play App Signing](https://developer.android.com/studio/publish/app-signing#app-signing-google-play) · [Android App Bundles](https://developer.android.com/guide/app-bundle)

| Сборка | Ключ |
|---|---|
| `expo run:android`, `./gradlew assembleDebug` | debug key |
| локальная release-сборка | keystore из `signingConfigs`; в шаблоне RN/Expo это тоже debug key (`release { signingConfig signingConfigs.debug }`), поэтому в Play её не загрузить, пока не настроен свой keystore |
| любая сборка EAS: production AAB, preview APK, development build | upload key (keystore приложения в EAS); `signingConfigs` проекта EAS не использует |
| APK из Play у пользователей | app signing key |

**Путь через Play.** Вы загружаете `.aab`, подписанный upload key. По этой подписи Google проверяет, что загрузили вы, и до пользователей она не доходит. Затем Google генерирует из AAB APK под устройства и подписывает их app signing key. Сборки мимо Play (debug, preview APK, ручная раздача `.apk`) Google не видит, их подписываете вы.

**Следствия:**
- Приложение из Play и тестовый APK подписаны разными ключами, поэтому одно поверх другого не ставится: сначала удалить.
- Всё, что сверяет сертификат, должно знать отпечатки всех нужных ключей: `assetlinks.json` (иначе App Links не работают в тестовых сборках), Firebase и Google Sign-In (SHA-1). Для локальных сборок — ещё и отпечаток debug key.

Какой keystore реально подписывает каждый вариант сборки: `./gradlew signingReport` в `android/` (путь, alias, SHA-1/SHA-256).

### Утеря и хранение

📖 [Reset upload key](https://developer.android.com/studio/publish/app-signing#reset_upload_key) · [EAS: lost keystore](https://docs.expo.dev/app-signing/app-credentials/#lost-your-keystore-learn-how-to-reset)

| Потеряли | Последствие |
|---|---|
| upload key | не страшно: Play Console → App integrity → запрос на сброс upload key, отправляете сертификат новой пары (`.pem`) |
| ключ, которым подписаны APK вне Play (раздача `.apk` напрямую, другие сторы) | обновить приложение у пользователей невозможно: Android не поставит версию с другим сертификатом поверх старой |

Release keystore в репозиторий не коммитят: его хранят в EAS, в секретах CI или в менеджере паролей. Коммитить можно только debug keystore.

### Что внутри APK

📖 [apksigner](https://developer.android.com/tools/apksigner) · [Android App Bundles](https://developer.android.com/guide/app-bundle)

- **Манифест:** `android/app/src/main/AndroidManifest.xml` (Expo генерирует из `app.json`). Там package name, permissions, `intent-filter` для диплинков и App Links (`autoVerify="true"`). В сборке хранится в бинарном XML.
- **Блок подписи** (APK Signature Scheme v2/v3): отдельный блок внутри zip, перед central directory. В нём хэши всего содержимого архива, подпись этих хэшей приватным ключом и сертификат с публичным ключом для проверки. Поменял любой байт — подпись не сходится. Один APK — один ключ и один сертификат.
- **Аналога entitlements и provisioning profile нет.** Всё, что приложение «заявляет», лежит в манифесте, а манифест защищён общей подписью APK.
- **Что проверяет Android:** при установке — что подпись сходится с сертификатом внутри; при обновлении — ещё и что сертификат совпадает с сертификатом установленной версии.
- **App Links:** при установке Android сам скачивает `https://домен/.well-known/assetlinks.json` для каждого хоста из `intent-filter` с `autoVerify` и сверяет `package_name` + `sha256_cert_fingerprints` с сертификатом установленного APK. Поэтому туда кладут SHA-256 app signing key, а чтобы App Links работали и в сборках мимо Play — ещё и SHA-256 upload key (`sha256_cert_fingerprints` — массив).
- **Посмотреть:** `apksigner verify --print-certs app.apk` (сертификат и SHA-256), `aapt2 dump xmltree app.apk --file AndroidManifest.xml` (манифест).

### Публикация

📖 [EAS Build](https://docs.expo.dev/build/introduction/) · [EAS Submit](https://docs.expo.dev/submit/introduction/) · [Submit to Google Play](https://docs.expo.dev/submit/android/) · [Google Play Developer API](https://developers.google.com/android-publisher) · [Creating a Google Service Account](https://expo.fyi/creating-google-service-account)

- `eas build` только **собирает** бинарник (APK/AAB) и кладёт его на серверы Expo. В Play не публикует.
- `eas submit` — отдельная команда, заливает уже собранный билд в Play Console или App Store Connect.

```bash
eas build  -p android --profile=development   # для локального тестирования, обычно internal distribution
eas build  -p android --profile=production    # AAB для публикации
eas submit -p android --profile=production    # загрузка в Play Console
```

Профили (`development` / `preview` / `production`) описываются в `eas.json`.

**Google Play Developer API** (`androidpublisher/v3`) — программный доступ к тому же, что делается руками в Play Console: сабмит билдов, смена трека, метаданные, in-app products, отзывы. Плюс проверка покупок с сервера, которую руками не заменить. Статистики и отчётов в нём нет. Публикация идёт через модель **Edits** — транзакция `edits.insert` → загрузка → `edits.tracks.update` → `edits.commit`; до коммита ничего не публикуется.

**Service Account Key** (`.json`) — ключ доступа к этому API, к подписи билда отношения не имеет. Создаётся в Google Cloud Console, права выдаются в Play Console → Users and permissions, хранится в EAS на уровне аккаунта, бессрочный. Нужен **только для автоматизации** (`eas submit`, fastlane, CI); при ручной загрузке AAB через Play Console не нужен.

## iOS

📖 [Apple: Certificates overview](https://developer.apple.com/help/account/certificates/certificates-overview) · [EAS: iOS credentials](https://docs.expo.dev/app-signing/app-credentials/#ios) · [Submit to App Store](https://docs.expo.dev/submit/ios/)

Нужен платный Apple Developer Program ($99/год). Релиз возможен **только** через App Store Connect.

### Сущности

📖 [EAS: Provisioning profiles](https://docs.expo.dev/app-signing/app-credentials/#provisioning-profiles) · [EAS: Distribution certificate](https://docs.expo.dev/app-signing/app-credentials/#distribution-certificate)

| Сущность                              | Что это                                                                                                                                                  | Где живёт                                     | Срок                                     |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- | ---------------------------------------- |
| **Bundle ID**                         | уникальное имя приложения (`com.company.app`, `com.company.app.dev`)                                                                                     | проект                                        | бессрочно                                |
| **App ID**                            | Bundle ID + список разрешённых **capabilities**                                                                                                          | проект                                        | бессрочно                                |
| **Development Certificate**           | его приватным ключом подписывают dev-сборки для запуска на своих устройствах из Xcode                                                                    | аккаунт/команда, общий                        | 1 год                                    |
| **Distribution Certificate**          | его приватным ключом подписывают сборки Ad Hoc и App Store / TestFlight; для App Store подпись проверяет Apple при загрузке, потом переподписывает своей | аккаунт/команда, общий на все приложения      | 1 год                                    |
| **Development Provisioning Profile**  | App ID + development cert + список UDID устройств разработчиков                                                                                          | проект                                        | ~1 год                                   |
| **Ad Hoc Provisioning Profile**       | App ID + distribution cert + список UDID тестовых устройств                                                                                              | проект                                        | ~1 год                                   |
| **App Store Provisioning Profile**    | App ID + distribution cert, **без** списка устройств                                                                                                     | проект                                        | ~1 год, automatic signing продлевает сам |
| **Apple Push Key / APN Key** (`.p8`)  | ключ для пушей через APNs                                                                                                                                | аккаунт/команда, работает для всех приложений | бессрочно                                |
| **App Store Connect API Key** (`.p8`) | программный доступ к App Store Connect без интерактивного логина и 2FA (Issuer ID + Key ID + файл, скачивается один раз)                                 | аккаунт/команда                               | бессрочно, отзывается вручную            |

**Правило:** типов сертификатов всего два — Development (дебаг на устройстве) и Distribution (всё публикуемое). Provisioning profile, наоборот, **не один**: под один App ID одновременно живут development, ad hoc и store-профили. Каждый профиль привязан к связке App ID + тип назначения + соответствующий тип сертификата и не шарится между Bundle ID.

ASC API Key покрывает весь API App Store Connect (не только загрузку билда: TestFlight-группы, метаданные, отчёты), а его права зависят от роли, с которой он создан (Admin / App Manager / Developer).

### Capabilities и runtime-разрешения

📖 [EAS: iOS capabilities](https://docs.expo.dev/build-reference/ios-capabilities/) · [Apple: Capabilities](https://developer.apple.com/documentation/xcode/capabilities) · [Apple: Requesting access to protected resources](https://developer.apple.com/documentation/uikit/requesting-access-to-protected-resources) · [Expo: ios.entitlements](https://docs.expo.dev/versions/latest/config/app/#entitlements)

| | Capabilities | Runtime-разрешения |
|---|---|---|
| Примеры | Push Notifications, Sign in with Apple, HealthKit, App Groups, Associated Domains, iCloud | гео, камера, фото, микрофон |
| Что это | что Apple разрешила приложению в принципе | что разрешил пользователь на устройстве |
| Файл в проекте | `ios/MyApp/MyApp.entitlements` | `ios/MyApp/Info.plist` — только **тексты** для системного окна (`NSCameraUsageDescription`); без текста iOS уронит приложение при запросе |
| Кто решает | Apple: при установке сверяет с provisioning profile | пользователь: в рантайме, когда код вызывает запрос |
| Связь с App ID и порталом | галочка в App ID обязательна | никакой |

Некоторым функциям нужны оба: push (capability + вопрос «разрешить уведомления?»), HealthKit (capability + разрешение на каждый тип данных). iCloud, App Groups и Associated Domains пользователя ни о чём не спрашивают.

- **iCloud** — хранение **своих** данных приложения в iCloud пользователя: CloudKit, папка в iCloud Drive, key-value. Не доступ ко всему iCloud: фото, даже лежащие в iCloud, — runtime-разрешение.
- **Associated Domains** — связь с сайтом: `applinks:` (universal links, см. [[Deep Links]]), `webcredentials:` (автозаполнение паролей с сайта), `appclips:`.

**Где включаются:**
1. Apple Developer Portal → Certificates, Identifiers & Profiles → Identifiers → App ID → чекбоксы.
2. Xcode → Target → Signing & Capabilities → «+ Capability» (создаёт или обновляет `.entitlements`).
3. Expo: `.entitlements` генерирует `npx expo prebuild` из `app.json` — поля `ios.associatedDomains`, `ios.usesAppleSignIn`, `ios.usesIcloudStorage`, сырые ключи в `ios.entitlements`, а также config plugins библиотек (`expo-notifications` добавляет `aps-environment`). EAS при сборке приводит галочки App ID на портале к entitlements проекта: недостающие включает, лишние выключает.

Capability работает только в связке из трёх частей: галочка в App ID, provisioning profile с ней и `.entitlements` в сборке. Entitlements вшивает в подпись твой сертификат, профиль подписывает Apple; iOS при установке проверяет, что запрошенное в entitlements есть в профиле, поэтому «дописать себе» право нельзя. После добавления capability профиль нужно перегенерировать (automatic signing делает это сам).

### Что внутри ipa

📖 [TN3125: Inside code signing — provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)

**Исходники** (в Expo их генерирует `npx expo prebuild` из `app.json`):
- `ios/MyApp/Info.plist` — метаданные: bundle ID, версия, custom scheme (`CFBundleURLTypes` → `CFBundleURLSchemes`), тексты runtime-разрешений.
- `ios/MyApp/MyApp.entitlements` — plist с запрашиваемыми правами. Xcode берёт его по build setting `CODE_SIGN_ENTITLEMENTS`:
```xml
<key>com.apple.developer.associated-domains</key>
<array><string>applinks:example.com</string></array>
<key>aps-environment</key>
<string>production</string>
```
При подписи к ним добавляются обязательные: `application-identifier` = `TEAMID.com.example.app`, `com.apple.developer.team-identifier`, `keychain-access-groups`, `get-task-allow` (`true` только в debug — разрешает подключать отладчик).

**Результат.** `.ipa` — это zip:
```
MyApp.ipa
└── Payload/MyApp.app/
    ├── MyApp                      ← исполняемый Mach-O; ВНУТРИ него блок подписи
    ├── Info.plist
    ├── main.jsbundle              ← JS-бандл React Native (обычный ресурс)
    ├── Frameworks/…               ← каждый framework подписан отдельно
    ├── embedded.mobileprovision   ← provisioning profile, подписан Apple
    └── _CodeSignature/
        └── CodeResources          ← plist с хэшами всех файлов бандла
```
Файла `.entitlements` в `.app` **нет**: его содержимое вшито в подпись бинарника.

**Блок подписи бинарника** (команда `LC_CODE_SIGNATURE` в Mach-O):
- **CodeDirectory** — хэши каждой страницы кода + хэши «особых слотов»: `Info.plist`, `CodeResources`, entitlements. Поменял хоть байт в бинарнике, `Info.plist`, `main.jsbundle` (через `CodeResources`) или entitlements — подпись не сходится.
- **Entitlements** — тот самый plist (в XML и DER).
- **CMS-подпись** над CodeDirectory — сделана **приватным ключом твоего сертификата** (`Apple Distribution: Company (TEAMID)`), приложена цепочка сертификатов: твой → Apple WWDR → Apple Root CA.

**`embedded.mobileprovision`** — CMS-конверт, подписанный **Apple**, внутри plist:
- `TeamIdentifier`, `ApplicationIdentifierPrefix` и `Entitlements` с `application-identifier` = `TEAMID.com.example.app` — для какого App ID;
- `Entitlements` — что **разрешено** (из галочек App ID). Для Associated Domains там `*` (любые домены), для пушей — `aps-environment`;
- `DeveloperCertificates` — какими сертификатами можно подписывать;
- `ProvisionedDevices` — список UDID (только development / ad hoc);
- `ExpirationDate`, `UUID`.

**Кто что подписал:**

| Что | Чем подписано |
|---|---|
| Бинарник + entitlements + хэши `Info.plist` и всех ресурсов | твой distribution/development сертификат |
| `embedded.mobileprovision` | Apple |
| Сборка из App Store на телефоне пользователя | **Apple переподписывает** своим сертификатом после ревью, entitlements сохраняются |

**Что проверяет iOS при установке и запуске:**
1. Подпись бинарника валидна, цепочка сертификата доходит до Apple Root.
2. Хэши страниц кода и ресурсов совпадают с CodeDirectory — ничего не менялось после подписи.
3. Профиль подписан Apple и не истёк; для dev/ad hoc — UDID устройства есть в `ProvisionedDevices`.
4. Сертификат, которым подписан бинарник, есть в `DeveloperCertificates` профиля.
5. `application-identifier` в entitlements совпадает с App ID профиля.
6. **Каждое entitlement из подписи разрешено в профиле** (`applinks:example.com` подпадает под `*`). Лишнее — установка отклоняется.

После установки системный демон `swcd` читает из entitlements `com.apple.developer.associated-domains` и идёт за AASA-файлами этих доменов (через CDN Apple) — дальше см. [[Deep Links]].

**Посмотреть своими глазами:**
```bash
unzip MyApp.ipa
codesign -d --entitlements :- Payload/MyApp.app       # entitlements из подписи
codesign -dvvv Payload/MyApp.app                      # Authority (цепочка), TeamIdentifier
security cms -D -i Payload/MyApp.app/embedded.mobileprovision   # профиль как plist
```

### Подпись локально и в EAS

📖 [Local credentials (credentials.json)](https://docs.expo.dev/app-signing/local-credentials/) · [Local builds](https://docs.expo.dev/build-reference/local-builds/) · [Managed credentials](https://docs.expo.dev/app-signing/managed-credentials/#generating-app-signing-credentials) · [Syncing credentials](https://docs.expo.dev/app-signing/syncing-credentials/)

- `eas build --profile development` — сборка на серверах Expo, credentials живут в `eas credentials` и там же видны.
- `npx expo run:ios` — подпись делает локально Xcode: Keychain на Mac + Apple ID, залогиненный в Xcode. EAS об этом не знает и покажет «not configured», хотя сертификат и профиль реально существуют — просто не в его системе учёта.
- Expo Go своего сертификата не требует: это готовое подписанное приложение, которое подгружает JS-бандл.

EAS умеет и генерировать сертификаты, и принимать готовые:
- **Автогенерация** — EAS сам ходит в Apple Developer API и создаёт сертификат и профиль от имени аккаунта (при первой настройке нужна авторизация с 2FA).
- **Загрузка своего** — `eas credentials` → «Provide my own» либо `credentials.json`. Важно для проекта с историей публикаций: нужно переиспользовать существующий Distribution-сертификат, а не плодить новый — у Apple есть лимит на число активных distribution-сертификатов на команду.

## Где что лежит в EAS

📖 [Inspecting credentials configuration](https://docs.expo.dev/app-signing/managed-credentials/#inspecting-credentials-configuration)

**Уровень аккаунта** (expo.dev → Account → Credentials) — общий пул, шарится между проектами: Apple Distribution Certificates, Apple Push Keys, App Store Connect API Keys, Apple Teams, Google Service Account Keys.

**Уровень проекта** (expo.dev → проект → Credentials или `eas credentials`) — привязано к Bundle ID / package name: на Android — upload keystore; на iOS — выбранный из общего пула distribution-сертификат + provisioning profile (всегда уникален для App ID).

Если под окружения (dev / staging / prod) заведены разные Bundle ID, под каждый нужен свой App ID и свой provisioning profile. Distribution certificate, Push Key и ASC API Key остаются общими на команду.

## Частые ошибки понимания
- «App signing key — альтернативный способ публикации». Нет: это следующий шаг после upload key. Разработчик подписывает upload-ключом, Google перевыпускает подпись своим.
- Ждать, что Android-ключ кто-то выдаст. Пару генерирует сам подписывающий (вы, EAS или Google), а сертификат самоподписанный.
- Коммитить release keystore. В репозиторий можно класть только debug keystore.
- Заводить service account ради ручной публикации. Он нужен только для CI и `eas submit`.
- Считать, что `eas build` публикует приложение. Он только собирает.
- Путать capabilities с runtime-разрешениями и искать чекбокс «доступ к камере» на портале Apple.
- Считать, что в `Info.plist` задаётся само разрешение. Там только текст для окна запроса, разрешение даёт пользователь.
- Делать отдельный Distribution-сертификат под Ad Hoc и под App Store. Сертификат один и тот же, различаются профили.
- Создавать новый сертификат на проекте с историей публикаций вместо загрузки существующего `.p12`.
- Считать, что «EAS не видит credentials» = их нет: при `expo run:ios` подпись живёт в Keychain, мимо учёта EAS.

## Мнемоника (iOS)
Сертификат — один, профилей — много. Сертификат — это подпись разработчика или команды, от приложения к приложению она не меняется. Provisioning profile — отдельная бумажка под каждую комбинацию «какое приложение + для чего», их естественно много.

Якорь: истекает раз в год и скачивается файлом (`.cer` / `.p12`) → это сертификат. Содержит список устройств и привязано к одному Bundle ID → это provisioning profile.

## Связи
- [[Deep Links]] — universal links требуют entitlement и capability Associated Domains, то есть упираются в подпись и provisioning profile; App Links сверяются с SHA-256 ключа Play App Signing.
- [[Ключи, подписи и сертификаты]] — основа: пара ключей, подпись, сертификат, CSR, форматы хранилищ.
