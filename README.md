<div align="center">

  <h1>⚡ Ibrahem Mohamed Khalil</h1>
  <h3><b>Senior Mobile Developer | Android, Flutter &amp; KMP</b></h3>
  <p><i>9+ Years Native Android (Kotlin, Jetpack Compose) • 3+ Years Cross-Platform (Flutter, KMP, CMP) • Multi-Module Clean Architecture &amp; CI/CD</i></p>

  <p>
    <img src="https://img.shields.io/badge/Experience-9%2B%20Years-0284C7?style=for-the-badge&logo=android&logoColor=white" alt="Experience" />
    <img src="https://img.shields.io/badge/Focus-Android%2C%20Flutter%20%26%20KMP-7C3AED?style=for-the-badge&logo=flutter&logoColor=white" alt="Focus" />
    <img src="https://img.shields.io/badge/Google_Play-30%20Live%20Apps-3DDC84?style=for-the-badge&logo=google-play&logoColor=black" alt="Google Play Apps" />
    <img src="https://img.shields.io/badge/Quality-80%25%2B%20TDD%20Coverage-E11D48?style=for-the-badge&logo=checkmarx&logoColor=white" alt="Quality" />
  </p>

</div>

---

## 🎯 Engineering Impact & Core Metrics

<div align="center">
<table>
  <tr>
    <td align="center" width="25%">
      <h3>🏆 9+ Years</h3>
      <p><b>Mobile Engineering</b><br/><i>9 Yrs Android • 3 Yrs Flutter &amp; KMP/CMP</i></p>
    </td>
    <td align="center" width="25%">
      <h3>📲 30 Live Apps</h3>
      <p><b>Google Play Portfolio</b><br/><i>2 Core + 28 White-Label Studio Apps</i></p>
    </td>
    <td align="center" width="25%">
      <h3>⚡ -40% Startup</h3>
      <p><b>Performance Gains</b><br/><i>Baseline Profiles &amp; Compose Migration</i></p>
    </td>
    <td align="center" width="25%">
      <h3>🛡️ 80%+ Coverage</h3>
      <p><b>Automated Quality</b><br/><i>JUnit 5, MockK, Turbine &amp; Widget Tests</i></p>
    </td>
  </tr>
</table>
</div>

```yaml
# ─── Engineering Profile ──────────────────────────────────────────────────────
engineer: "Ibrahem Mohamed Khalil"
location: "Alexandria, Egypt"
current_roles:
  - "Mobile Developer & Android Developer @ Devo Inv (Jan 2026 – Present)"
  - "Mobile Developer (Part-Time / Consulting) @ Freelance (Jan 2023 – Present)"
education: "Bachelor of Management Information Systems — Alexandria University (2017)"

architectural_pillars:
  cross_platform_native: ["Kotlin", "Dart", "Flutter", "KMP / CMP", "Jetpack Compose", "Java"]
  state_and_patterns:    ["Clean Architecture", "Multi-Module", "BLoC / Cubit", "StateFlow", "Riverpod", "MVVM / MVI"]
  offline_first_data:    ["Room", "DataStore", "Drift (SQLite)", "SQLDelight", "Hive", "Secure Storage"]
  enterprise_security:   ["OAuth2 / JWT", "SSL/TLS Pinning", "Stripe SDK", "MethodChannel / EventChannel"]
  release_automation:    ["GitHub Actions", "Fastlane", "Google Play Console", "App Store Connect"]
```

---

## 🏛️ System Architecture & CI/CD Blueprints

### 1. Clean Architecture & Offline-First Data Flow
Every application is engineered with strict **Unidirectional Data Flow (UDF)**, clean module boundaries, and **Offline-First** persistence to keep data reliable on unstable networks.

```mermaid
flowchart LR
    subgraph UI ["🎨 Presentation Layer"]
        direction TB
        W["Flutter Widgets &<br/>Jetpack Compose (M3)"]
        S["BLoC / Cubit • Riverpod<br/>StateFlow • GoRouter"]
        W --> S
    end

    subgraph DOM ["🧠 Domain Layer (Pure)"]
        direction TB
        U["UseCases & Interactors"]
        E["Immutable Entities (Freezed)<br/>Repository Contracts"]
        U --> E
    end

    subgraph DATA ["🔄 Data & Native Layer"]
        direction TB
        R["Repository Orchestrator<br/>(Single Source of Truth)"]
        L["💾 Local: Room • DataStore • Drift • SQLDelight"]
        N["🌐 Remote: Retrofit • OkHttp • Dio • Ktor"]
        P["🔌 Native: MethodChannel • EventChannel • Stripe"]
        R --> L & N & P
    end

    UI ==>|"Intents / Events"| DOM
    DOM ==>|"Clean Boundaries"| DATA

    style UI fill:#0F172A,stroke:#38BDF8,stroke-width:2px,color:#F8FAFC
    style DOM fill:#1E1B4B,stroke:#A855F7,stroke-width:2px,color:#F8FAFC
    style DATA fill:#064E3B,stroke:#10B981,stroke-width:2px,color:#F8FAFC
```

### 2. Multi-Tenant White-Label Release Factory
Automated single-codebase pipeline powering branding, testing, signing, and parallel releases for **30 live production apps** on Google Play:

```mermaid
flowchart LR
    A["📦 Core Monorepo<br/>Multi-Module UI & Domain"] ==> B["🎨 Flavor Engine<br/>Dynamic Themes & Assets"]
    B ==> C["🧪 CI Quality Gate<br/>JUnit 5, MockK & UI Tests"]
    C ==> D["🚀 Fastlane & GH Actions<br/>Automated Signing"]
    D ==> E["📲 Google Play<br/>30 Live Production Apps"]

    style A fill:#1E293B,stroke:#38BDF8,stroke-width:2px,color:#F8FAFC
    style B fill:#311042,stroke:#E879F9,stroke-width:2px,color:#F8FAFC
    style C fill:#064E3B,stroke:#34D399,stroke-width:2px,color:#F8FAFC
    style D fill:#451A03,stroke:#FBBF24,stroke-width:2px,color:#F8FAFC
    style E fill:#1E1B4B,stroke:#818CF8,stroke-width:2px,color:#F8FAFC
```

---

## 🛠️ Production Technology Matrix

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>📱 Languages &amp; Cross-Platform</h4>
      <p>
        <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" />
        <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" />
        <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" />
        <img src="https://img.shields.io/badge/KMP_%2F_CMP-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" />
        <img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" />
        <img src="https://img.shields.io/badge/Android_Native-3DDC84?style=for-the-badge&logo=android&logoColor=black" />
        <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
        <img src="https://img.shields.io/badge/Coroutines_%2F_RxJava-7F52FF?style=for-the-badge" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>🏛️ Architecture, State &amp; DI</h4>
      <p>
        <img src="https://img.shields.io/badge/Clean_Architecture-059669?style=for-the-badge" />
        <img src="https://img.shields.io/badge/Multi--Module-EA580C?style=for-the-badge" />
        <img src="https://img.shields.io/badge/BLoC_%2F_Cubit-02569B?style=for-the-badge&logo=flutter&logoColor=white" />
        <img src="https://img.shields.io/badge/StateFlow_%2F_Riverpod-0175C2?style=for-the-badge" />
        <img src="https://img.shields.io/badge/MVVM_%2F_MVI-7C3AED?style=for-the-badge" />
        <img src="https://img.shields.io/badge/Hilt_%2F_Dagger_2-3DDC84?style=for-the-badge&logo=android&logoColor=black" />
        <img src="https://img.shields.io/badge/Koin_%2F_GetIt-0284C7?style=for-the-badge" />
        <img src="https://img.shields.io/badge/GoRouter_%2F_Deep_Linking-4F46E5?style=for-the-badge" />
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🌐 Networking, Storage &amp; Native Interop</h4>
      <p>
        <img src="https://img.shields.io/badge/Retrofit_%2F_OkHttp-2563EB?style=for-the-badge" />
        <img src="https://img.shields.io/badge/Dio_%2F_Ktor-0284C7?style=for-the-badge" />
        <img src="https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white" />
        <img src="https://img.shields.io/badge/WebSockets-1E293B?style=for-the-badge" />
        <img src="https://img.shields.io/badge/Room_%2F_DataStore-003B57?style=for-the-badge&logo=sqlite&logoColor=white" />
        <img src="https://img.shields.io/badge/Drift_%2F_SQLDelight-0F766E?style=for-the-badge&logo=sqlite&logoColor=white" />
        <img src="https://img.shields.io/badge/Hive_%2F_Secure_Storage-F59E0B?style=for-the-badge" />
        <img src="https://img.shields.io/badge/Method_%26_EventChannel-02569B?style=for-the-badge" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>🚀 CI/CD, Cloud, Payments &amp; Testing</h4>
      <p>
        <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white" />
        <img src="https://img.shields.io/badge/Fastlane-00F200?style=for-the-badge&logo=fastlane&logoColor=black" />
        <img src="https://img.shields.io/badge/Stripe_SDK-635BFF?style=for-the-badge&logo=stripe&logoColor=white" />
        <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" />
        <img src="https://img.shields.io/badge/Google_Play-414141?style=for-the-badge&logo=google-play&logoColor=white" />
        <img src="https://img.shields.io/badge/App_Store-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" />
        <img src="https://img.shields.io/badge/JUnit5_%E2%80%A2_MockK_%E2%80%A2_Turbine-10B981?style=for-the-badge" />
        <img src="https://img.shields.io/badge/Compose_%26_Widget_Tests-059669?style=for-the-badge" />
      </p>
    </td>
  </tr>
</table>

---

## 🏆 Selected Projects & Case Studies

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🏋️‍♂️ <a href="https://play.google.com/store/apps/details?id=com.appital.classfit.client">ClassFit</a> &amp; <a href="https://play.google.com/store/apps/details?id=com.appital.classfit">Business</a></h3>
      <p>
        <img src="https://img.shields.io/badge/Role-Senior_Android_Dev-7C3AED?style=flat-square" />
        <img src="https://img.shields.io/badge/Stack-Kotlin_%26_Compose-0284C7?style=flat-square" />
      </p>
      <ul>
        <li>Built real-time class booking, calendar syncing, and recurring <b>Stripe SDK</b> subscriptions for a fitness platform used daily by <b>thousands of active users</b>.</li>
        <li>Engineered <b>offline-first studio check-ins</b> with Room, DataStore, and encrypted storage.</li>
        <li>Secured customer and business apps with OAuth2, JWT, and SSL/TLS certificate pinning.</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>🏭 <a href="https://play.google.com/store/apps/dev?id=5234512184934769300">Multi-Tenant White-Label Suite</a></h3>
      <p>
        <img src="https://img.shields.io/badge/Role-Senior_Android_Dev-059669?style=flat-square" />
        <img src="https://img.shields.io/badge/Live-30_Google_Play_Apps-E11D48?style=flat-square" />
      </p>
      <ul>
        <li>Engineered a single-codebase white-label Android ecosystem powering <b>28 branded fitness &amp; wellness studio apps</b> alongside the 2 core ClassFit apps.</li>
        <li>Configured dynamic Material Design 3 theming, environment-based assets, and <b>Fastlane + GitHub Actions</b> build flavors for parallel releases.</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>🎬 Eleven App</h3>
      <p>
        <img src="https://img.shields.io/badge/Role-Senior_Mobile_Engineer-0284C7?style=flat-square" />
        <img src="https://img.shields.io/badge/Stack-Android_%26_Kotlin-F59E0B?style=flat-square" />
      </p>
      <ul>
        <li>Built responsive video playback screens and local caching pipelines enabling students to watch lessons <b>offline with low buffering</b>.</li>
        <li>Optimized playback reliability and rendering performance across diverse Android devices.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>🛍️ Ciel Étoilé (E-Commerce)</h3>
      <p>
        <img src="https://img.shields.io/badge/Role-Freelance-0284C7?style=flat-square" />
        <img src="https://img.shields.io/badge/Stack-Flutter_%26_Dart-02569B?style=flat-square" />
      </p>
      <ul>
        <li>Built the cross-platform shopping app for <a href="https://cieletoile-eg.com">Ciel Étoilé Egypt</a> with seasonal collections, color/size variants, and fast search.</li>
        <li>Implemented <b>Arabic (RTL) / English (LTR)</b> localization, persistent cart, promo-code checkout, and order tracking.</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>🏗️ <a href="https://github.com/ibrahemk/kitchen_factory">Kitchen Factory</a></h3>
      <p>
        <img src="https://img.shields.io/badge/Role-Freelance-059669?style=flat-square" />
        <img src="https://img.shields.io/badge/Stack-Flutter_%26_Clean_Arch-02569B?style=flat-square" />
      </p>
      <ul>
        <li>Built a cross-platform Flutter app using <b>Clean Architecture</b> with strict separation across presentation, domain, and data layers.</li>
        <li>Integrated REST APIs and local SQLite persistence for factory production workflows and reporting.</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>📋 <a href="https://github.com/ibrahemk/micor_repoter">Micro Reporter</a></h3>
      <p>
        <img src="https://img.shields.io/badge/Role-Freelance-7C3AED?style=flat-square" />
        <img src="https://img.shields.io/badge/Stack-Flutter_%26_Offline_Sync-02569B?style=flat-square" />
      </p>
      <ul>
        <li>Built a field and operational reporting app with structured data capture forms and local persistence.</li>
        <li>Implemented <b>background API synchronization</b> for reliable reporting in low-connectivity field environments.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 📲 Published Android Apps on Google Play (30 Live Apps)

All **30 Android applications** published under the [**ClassFit Technologies Google Play Developer Portfolio**](https://play.google.com/store/apps/dev?id=5234512184934769300) were engineered and shipped through my Multi-Module Android &amp; Fastlane white-label architecture:

### Core Platform Apps
- [**ClassFit**](https://play.google.com/store/apps/details?id=com.appital.classfit.client) — Client booking, schedules, memberships &amp; Stripe payments
- [**ClassFit for Business**](https://play.google.com/store/apps/details?id=com.appital.classfit) — Studio management, attendance check-ins &amp; business operations

### Branded White-Label Studio Apps (28 Live Apps)

| | | |
| :--- | :--- | :--- |
| [BOx Studio](https://play.google.com/store/apps/details?id=com.appital.classfit.BOxStudio) | [Murphy Fitness](https://play.google.com/store/apps/details?id=com.appital.classfit.MurphyFitness) | [Oak and Core](https://play.google.com/store/apps/details?id=com.appital.classfit.OakandCore) |
| [StrongHer Studio](https://play.google.com/store/apps/details?id=com.appital.classfit.StrongHer) | [London Ballet Classes](https://play.google.com/store/apps/details?id=com.appital.classfit.LondonBalletClasses) | [Studio Move](https://play.google.com/store/apps/details?id=com.appital.classfit.StudioMove) |
| [Kore Reformer Garstang](https://play.google.com/store/apps/details?id=com.appital.classfit.KoreReformerGarstang) | [Kore Reformer Blackpool](https://play.google.com/store/apps/details?id=com.appital.classfit.KoreReformerBlackpool) | [Kore Reformer Lancaster](https://play.google.com/store/apps/details?id=com.appital.classfit.KoreReformerLancaster) |
| [The Willow Centre](https://play.google.com/store/apps/details?id=com.appital.classfit.TheWillowCentre) | [Happy Hour Fitness](https://play.google.com/store/apps/details?id=com.appital.classfit.HappyHourFitness) | [Club Reformer Studios](https://play.google.com/store/apps/details?id=com.appital.classfit.ClubReformerStudios) |
| [Cloud Nine Active](https://play.google.com/store/apps/details?id=com.appital.classfit.CloudNine) | [Wright Way Fitness](https://play.google.com/store/apps/details?id=com.appital.classfit.WrightWayFitness) | [Elucidate Studio](https://play.google.com/store/apps/details?id=com.appital.classfit.ElucidateStudio) |
| [The Sculpt Club Pilates](https://play.google.com/store/apps/details?id=com.appital.classfit.TheSculptClubPilates) | [Fierce Fit Studio](https://play.google.com/store/apps/details?id=com.appital.classfit.FierceFitStudio) | [Solitude Pilates](https://play.google.com/store/apps/details?id=com.appital.classfit.SolitudePilates) |
| [LV Fitness Studio](https://play.google.com/store/apps/details?id=com.appital.classfit.LVFitnessStudio) | [Enhance Fitness Pitt Town](https://play.google.com/store/apps/details?id=com.appital.classfit.EnhanceFitness) | [Vibe &amp; Pointe Barre](https://play.google.com/store/apps/details?id=com.appital.classfit.VibePointeBarre) |
| [XIDANCEUK](https://play.google.com/store/apps/details?id=com.appital.classfit.XIDance) | [Lavish Glow Pilates Studio](https://play.google.com/store/apps/details?id=com.appital.classfit.LGPS) | [Pure Boxing](https://play.google.com/store/apps/details?id=com.appital.classfit.Pboxing) |
| [Physio Pilates NP](https://play.google.com/store/apps/details?id=com.appital.classfit.PPNP) | [Four Physio &amp; Health](https://play.google.com/store/apps/details?id=com.appital.classfit.FourPH) | [Studio TwentyFive](https://play.google.com/store/apps/details?id=com.appital.classfit.StudioTF) |
| [Soul Seed Yoga](https://play.google.com/store/apps/details?id=com.appital.classfit.soulseedyoga) | [Browse Full Portfolio →](https://play.google.com/store/apps/dev?id=5234512184934769300) | |

---

## 📈 Career Progression

```mermaid
flowchart LR
    E0["<b>2017 – 2019</b><br/>Junior Android Dev<br/><b>Venture Appital</b><br/><i>Java, Kotlin &amp; REST</i>"]
    E1["<b>2019 – 2020</b><br/>Mid-Senior Mobile Dev<br/><b>Easy Index</b><br/><i>REST &amp; WebSockets</i>"]
    E2["<b>2019 – 2022</b><br/>Mid-Senior Android Dev<br/><b>Venture Appital</b><br/><i>OAuth2, Room &amp; 80% TDD</i>"]
    E3["<b>2022 – 2026</b><br/>Senior Android Dev<br/><b>Venture Appital</b><br/><i>Compose, -40% Startup &amp; 30 Live Apps</i>"]
    E4["<b>2023 – Present</b><br/>Mobile Dev Consultant<br/><b>Freelance</b><br/><i>Flutter, KMP/CMP &amp; Multi-Module</i>"]
    E5["<b>2026 – Present</b><br/>Mobile &amp; Android Dev<br/><b>Devo Inv</b><br/><i>Flutter Migration &amp; CI/CD</i>"]

    E0 ==> E1 ==> E2 ==> E3 ==> E4 ==> E5

    style E0 fill:#0F172A,stroke:#475569,stroke-width:2px,color:#F8FAFC
    style E1 fill:#1E293B,stroke:#64748B,stroke-width:2px,color:#F8FAFC
    style E2 fill:#1E1B4B,stroke:#818CF8,stroke-width:2px,color:#F8FAFC
    style E3 fill:#3B0764,stroke:#C084FC,stroke-width:2px,color:#F8FAFC
    style E4 fill:#0C4A6E,stroke:#38BDF8,stroke-width:2px,color:#F8FAFC
    style E5 fill:#064E3B,stroke:#34D399,stroke-width:2px,color:#F8FAFC
```

---

## 📊 GitHub Engineering Telemetry

<div align="center">
  <img height="175" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=ibrahemk&theme=tokyonight" alt="Profile Details" />
</div>

<div align="center">
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=ibrahemk&theme=tokyonight" alt="Top Languages" />
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=ibrahemk&theme=tokyonight" alt="GitHub Stats" />
  <img height="165" src="https://streak-stats.demolab.com?user=ibrahemk&theme=tokyonight&hide_border=true" alt="GitHub Streak" />
</div>

---

<div align="center">
  <h3>🤝 Let's Connect &amp; Build Scalable Mobile Products</h3>
  <p><i>Senior Mobile Developer • Android (Kotlin, Jetpack Compose), Flutter &amp; Kotlin Multiplatform (KMP/CMP)</i></p>
  <p>
    <a href="https://www.linkedin.com/in/ibrahem-khaleel-b0a137145">
      <img src="https://img.shields.io/badge/LinkedIn-Ibrahem_Khalil-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    <a href="mailto:ibrahemkhalil205@gmail.com">
      <img src="https://img.shields.io/badge/Gmail-ibrahemkhalil205@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" />
    </a>
    <a href="https://play.google.com/store/apps/dev?id=5234512184934769300">
      <img src="https://img.shields.io/badge/Google_Play-30_Live_Apps-3DDC84?style=for-the-badge&logo=google-play&logoColor=black" alt="Google Play" />
    </a>
    <a href="https://github.com/ibrahemk">
      <img src="https://img.shields.io/badge/GitHub-@ibrahemk-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
    </a>
  </p>
</div>
