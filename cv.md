# Nutdanai Jantarawong
Senior Mobile Developer · iOS · Android · Flutter

Email: nutdanai.jantarawong@gmail.com | LinkedIn: linkedin.com/in/nutdanai-jantarawong | Web: nutdanai-j.github.io | Chiang Mai, Thailand (UTC+7) · Open to remote or relocation

## Summary
Senior mobile developer with 14 years shipping iOS, Android, Flutter and Kotlin Multiplatform apps for German, Swiss, UK and Thai clients. Built BUZZWOO!'s in-house RLAX booking app on Android (4.9-star rating, 10K+ downloads, 73 releases) and the company's AI plugin for mobile developers. Mentors Flutter developers. Sole mobile developer of the Royal Society for Blind Children's audiobook app, recognized at Cannes Lions and the Webby Awards.

## Experience

### Senior Mobile Developer, BUZZWOO! GmbH & Co. KG (Sep 2016 – Present)
Chiang Mai, Thailand · Remote with German teams · client apps for brands in Germany, Switzerland and the UK, plus in-house products
- Mentored two mid-level Flutter developers and one Flutter intern through code review, onboarding and project handovers
- Built the company's Claude Code plugin that helps mobile developers port features between iOS and Android and find differences
- Authored the company Android Kotlin style guide and project template (MVVM, Dagger, CI, fastlane track promotion)
- Maintained Apple Enterprise signing infrastructure with fastlane match for 16 in-house and client apps
- Set up GitLab CI and fastlane release pipelines across Android, iOS and Flutter client apps

**RLAX** · Lead Android Developer, iOS contributor · Android · iOS (2020 – 2026) · rlax.com
Stack: Kotlin, Coroutines, Jetpack Compose, MVVM, Dagger, Retrofit, Firebase, Omise, Swift, SwiftUI
Google Play: https://play.google.com/store/apps/details?id=de.buzzwoo.rlax
- Built BUZZWOO!'s in-house wellness booking app RLAX on Android, shipping 73 Play Store releases (4.9-star rating, 10K+ downloads)
- Co-developed SwiftUI features and App Store releases for the iOS app (10.5K downloads in 2026)
- Cut Google Play user-perceived crash rate from 11% to 1.5% by triaging Sentry reports and fixing root causes
- Integrated Omise card payments end to end into the RLAX Android booking flow
- Migrated most of the app from XML and Fragment screens to Jetpack Compose, including the new Home Care booking vertical
- Fixed cold-start, Compose list-key and fragment-lifecycle crashes, then added a startup test to catch regressions
- Built in-app chat with Firestore, push notifications, deep links and read receipts
- Connected web survey forms to native Android booking screens, closing the web view automatically on submission, with unit tests
- Built a Play vitals tool that clusters crashes and ANRs per build, then fixed the app's largest crash cluster
- Modernized the build with a version catalog, detekt and lint baselines, targetSdk 36 and 16 KB page-size compliance

**Bedtime Donations** · Sole Flutter Developer · Flutter · iOS · Android (2025) · bedtime-donations.com
Stack: Flutter, GetX, just_audio, ffmpeg, Firebase
Google Play: https://play.google.com/store/apps/details?id=de.buzzwoo.BedtimeDonations · App Store: https://apps.apple.com/app/id6751262460
- Built the Royal Society for Blind Children's audiobook app, recognized at Cannes Lions and the Webby Awards
- Developed the app alone from first commit to App Store and Google Play release (5K+ iOS, 1K+ Android downloads)
- Made the app work with VoiceOver and TalkBack by adding semantic labels and fixing focus order
- Built an EPUB reader that records the user's voice with sentence highlighting, plus an audiobook player with lock-screen controls
- Built a custom card-swipe carousel with hand-tuned Flutter animations

**Youth football training app, pre-launch, Germany** · Lead Mobile Developer · iOS · Android (2026)
Stack: SwiftUI, Jetpack Compose, RevenueCat, Firebase Cloud Messaging, fastlane
- Led native iOS and Android delivery for a youth football training product in a four-person team (PM, backend, two mobile)
- Co-designed drill API contracts with the backend developer, then built server-driven training plans and benchmark tests on iOS and Android
- Wrote 65 architecture decision records covering server-driven drills, localization and error flows
- Delivered iOS and Android features in parallel by directing seven Claude Code agents from reviewed plans and ADRs
- Reviewed 71 merge requests; smaller MRs and automated review cut median turnaround from 24 to under 2 hours
- Integrated subscriptions with RevenueCat, StoreKit and Play Billing, plus push notifications and a native video player
- Built a SwiftUI and Jetpack Compose design system and redesigned the full app on both platforms behind a feature flag
- Built the native iOS video player, Sign in with Apple and StoreKit subscriptions, backed by an in-app purchase test suite
- Built an in-app WKWebView browser in SwiftUI that blocks off-host navigation, with a matching web view on Android
- Built an error-handling system with an error matrix and dedicated error screens on both platforms

**DoenerCheck** · Mobile Developer (project takeover) · KMP · iOS · Android (2026) · doenercheck.app
Stack: Kotlin Multiplatform, Ktor, SQLDelight, kotlinx.serialization, SwiftUI, Jetpack Compose, Koin
- Took over a Kotlin Multiplatform app from another agency, migrated its API domain and replaced Sentry with Firebase Crashlytics
- Fixed shared KMP networking and error handling, including request timeouts, and added unit tests for the shared modules
- Added Firebase push on both platforms and set up dev/prod flavors and Kover coverage
- Set up fastlane delivery to TestFlight, Firebase App Distribution and Google Play
- Fixed Swift force-try crashes, added push notifications and completed the Privacy Manifest in a modular iOS app (Swift packages)

**Stuwe** · Flutter Developer (project takeover) · Flutter · iOS · Android (2024 – 2026) · my-stuwe.de
Stack: Flutter, Firebase App Distribution
App Store: https://apps.apple.com/app/id1411417238
- Maintained the Flutter canteen app for about 1.3K active Android devices, mostly in Germany, across 2024–2026 releases
- Fixed a production crash with a schema probe tool and a 68-check regression harness
- Brought the Android build to API 36 and 16 KB page-size compliance

**Meet Your Master** · Lead Flutter Developer · Flutter · iOS · Android (2024 – 2026) · meetyourmaster.de
Stack: Flutter, Clean Architecture, in-app purchases, Video player (better_player), OneSignal, ML Kit text recognition
Google Play: https://play.google.com/store/apps/details?id=com.meetyourmaster.app · App Store: https://apps.apple.com/app/id1437803703
- Built the video-learning app from the first commit through its production 2.0 launch
- Implemented subscriptions and per-course purchases on both stores, plus offline video downloads protected against file copying
- Shipped on-device ML Kit text recognition that reads redeem codes from the camera, plus social sign-in and Chromecast
- Bridged native iOS AVPlayer and Android ExoPlayer into Flutter through platform channels

**ORS** · Lead Flutter Developer · Flutter · iOS · Android (2022 – 2026)
Stack: Flutter, Firebase Cloud Messaging, QR scanning, fastlane
- Built a resident app in 13 languages, including right-to-left Arabic and Farsi, with in-app QR scanning
- Set up fastlane, App Center and push notifications, then prepared the handover to the client's team

**Tidely** · Flutter Developer · Flutter · Web (2022 – 2023) · tidely.com
Stack: Flutter Web, Dart, Docker, JIRA, Bitbucket
- Built the dashboard, cash-flow forecast and invoice transaction features of a liquidity-planning web app for German SMEs
- Joined Tidely's in-house product team as one of two BUZZWOO! Flutter developers on yearly contracts
- Simulated the backend on a Docker test server to build and verify features, tracked in JIRA and Bitbucket

**RLAX Therapist** · Lead Flutter Developer · Flutter · iOS · Android (2020 – 2023)
Stack: Flutter, BLoC, get_it, freezed, Hive, fastlane
- Created the therapist-side Flutter app, used by 729 therapists to date, and shipped 64 production releases to both stores
- Built job broadcast and integrated PromptPay QR payments, letting therapists accept bookings and get paid in-app
- Added Gherkin BDD tests, SonarQube and a GitLab CI pipeline with staging and production lanes
- Built background location tracking of therapists through platform channels to native iOS and Android location services

**Nubert nuReality** · Lead Android Developer · Android (2019 – 2023) · nubert.de/en
Stack: Kotlin, Coroutines, ARCore, Sceneform, MVVM, Dagger, Room
Google Play: https://play.google.com/store/apps/details?id=de.nubert.ar.app
- Took an AR speaker-placement prototype to a Google Play release (5K+ downloads) and maintained it for four years
- Processed 3D textures on background threads with Kotlin Coroutines and tuned them so AR speakers rendered on lower-spec Android devices
- Built 3D model placement with move, rotate and scale gestures using ARCore and Sceneform
- Built custom animations for the AR speaker-placement app

**ImuPro** · Android Developer · Android (2018 – 2019) · imupro.de
Stack: Kotlin, fastlane, HockeyApp
- Built a Kotlin diet app that imports test results by QR code and guides users through elimination and provocation phases

**Tele 5 (5flix)** · Android Developer · Android · tvOS (2017 – 2020) · tele5.de
Stack: Kotlin, Dagger, RxJava, Retrofit, JW Player, Chromecast
- Built login, tablet layouts, IMA video ads, privacy center and Chromecast support for a Kotlin streaming app
- Set up GitLab CI, fastlane and SonarQube, and led the AndroidX migration
- Prototyped an Apple TV client with TVML, Swift and JW Player

**Porsche Press Kit** · Android Developer · Android (2017 – 2018)
Stack: Java, GitLab CI, fastlane, SonarQube
- Built an offline-first press-event app with server sync, zip packages, offline video and event switching
- Set up GitLab CI, fastlane, SonarQube and Cucumber tests for the project

**ZEISS in-store lens app** · Android Developer · Android (2016 – 2017)
Stack: Java, OpenGL ES, GPUImage
- Built real-time camera filters with OpenGL shaders to simulate eyeglass lens distortion, coatings and tints
- Profiled GPU memory with Android Profiler and fixed leaks in the OpenGL camera rendering pipeline

### Mobile Application Developer, Cenixoft Co., Ltd. (Oct 2012 – Aug 2016)
Chiang Mai, Thailand
- Built native iOS and Android apps for Thai clients in Objective-C, Swift and Java
- Built BuilkSiteWalk, an iOS construction-site app for sharing on-site issues with the whole project team, plus a residence booking app

## Skills
- Languages: Kotlin, Swift, Dart, Java, Objective-C
- Mobile UI: Jetpack Compose, SwiftUI, Flutter, Flutter Web, Flutter platform channels (Swift, Kotlin), Android Views (XML layouts), UIKit, tvOS (TVML), Accessibility (VoiceOver, TalkBack, semantics), WKWebView, AR & camera (ARCore, OpenGL ES shaders)
- Architecture: MVVM, Clean Architecture, State management (BLoC / Cubit, GetX, Provider / Riverpod), Kotlin Multiplatform (KMP), Dependency injection (Dagger, Koin), Modularization, Server-driven UI
- Data & Networking: Video playback (AVPlayer, ExoPlayer, JW Player, Chromecast), Retrofit, kotlinx.serialization, Room, Firebase (Firestore, Authentication), Secure storage, REST APIs / JSON, API contract design, OAuth, Push notifications (FCM), In-app purchases (StoreKit, Play Billing, RevenueCat), Payments (Omise, PromptPay), Deep links
- Concurrency & Testing: Kotlin Coroutines & Flow, Swift Concurrency (async/await), XCTest, JUnit, Compose UI tests, Flutter widget & unit tests, BDD (Gherkin), Selenium, Robot Framework, Appium
- CI/CD & Release: fastlane, GitLab CI, Gradle (build variants, flavors), Google Play Console, Swift Package Manager, App Store Connect, Firebase App Distribution, SonarQube, Git
- Monitoring & Analytics: Firebase Crashlytics, Sentry, Firebase Analytics, Mixpanel, Android Studio Profiler, Memory leak analysis, Crash & ANR analysis (Play vitals)
- Ways of Working: Agile / Scrum, JIRA, Bitbucket, Docker (local test servers), Code review, Architecture decision records
- AI-assisted Development: Claude Code (custom plugin, skills, agents, hooks), AI-assisted code review (GitLab), Multi-agent workflows, Figma MCP (design-to-code)
- AI in Apps: On-device ML (Google ML Kit text recognition)

## Education
- B.S. Software Engineering, Chiang Mai University (2009 – 2013)

## Awards
- Webby People's Voice (Accessibility & Inclusion), Cannes Lions 3× Bronze, One Show Gold, NYF Grand Prix, Bedtime Donations campaign for the Royal Society for Blind Children (2026): sole Flutter developer of the recognized app
- Best Innovation, International ICT Innovative Services Contest, National Taiwan University (2012): iAirPollution iOS app

## Languages
Thai (Native), English (Professional working proficiency)
