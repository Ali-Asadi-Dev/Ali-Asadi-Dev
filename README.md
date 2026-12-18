# Ali Asadi

**Senior iOS Engineer · Fintech Lead** &nbsp; / &nbsp; [Résumé](https://github.com/Ali-Asadi-Dev/resume) · [LinkedIn](https://www.linkedin.com/in/ali-asadi-35509b63/) · [Email](mailto:asadi.0241@gmail.com)

I build native iOS apps and tools for the engineers who ship them. At **Hafhashtad (780)**, I lead iOS architecture and code review across three squads on a payments app serving **20M+ users**. My team and I rebuilt 29 feature packages in Swift 6 and SwiftUI while preserving 36 routes users take after a payment.

## Selected work

### [DesignParity](https://github.com/Ali-Asadi-Dev/DesignParity) · Swift, Vision, MCP

A screen can match 98% of a design and still be missing a label. I built a tool that compares a Figma frame with an iOS Simulator screenshot, identifies missing text and groups elements that moved together. The same check runs in a terminal, in CI or through an MCP client.

[Release 0.1.0](https://github.com/Ali-Asadi-Dev/DesignParity/releases/tag/v0.1.0) · [See the example report](https://github.com/Ali-Asadi-Dev/DesignParity/blob/example-output/report.md) · [How text matching works](https://github.com/Ali-Asadi-Dev/DesignParity/blob/main/Sources/ParityCore/TextDiff.swift)

### [TransferKit](https://github.com/Ali-Asadi-Dev/TransferKit) · Swift 6, actors, Swift Testing

A bank records a payment, but the phone never gets a receipt. Should the app retry? This runnable sample keeps the original request key, checks the bank’s ledger and handles a second tap while the first call is still in flight.

[Run the demo](https://github.com/Ali-Asadi-Dev/TransferKit#run-the-lost-response-scenario) · [Read the concurrency test](https://github.com/Ali-Asadi-Dev/TransferKit/blob/main/Tests/TransferKitTests/TransferTests.swift)

### Tamdid · [iOS / SwiftUI](https://github.com/Ali-Asadi-Dev/tamdid-IOS) · [Android / Jetpack Compose](https://github.com/Ali-Asadi-Dev/tamdid-android)

A subscription tracker with two native apps. If a plan renews on January 31, the next two dates should be February 28 and March 31 in a non-leap year. Both implementations run the same [billing and calendar examples](https://github.com/Ali-Asadi-Dev/tamdid-IOS/blob/main/shared/test-vectors/business-rules.json) to catch differences across platforms, currencies and languages.

<p>
  <a href="https://github.com/Ali-Asadi-Dev/tamdid-IOS"><img src="https://raw.githubusercontent.com/Ali-Asadi-Dev/tamdid-IOS/main/docs/screenshots/ios-en-home.png" width="172" alt="Tamdid on iOS, showing upcoming renewals"></a>
  <a href="https://github.com/Ali-Asadi-Dev/tamdid-IOS"><img src="https://raw.githubusercontent.com/Ali-Asadi-Dev/tamdid-IOS/main/docs/screenshots/ios-fa-home.png" width="172" alt="The same iOS view in Persian with right-to-left layout"></a>
  <a href="https://github.com/Ali-Asadi-Dev/tamdid-android"><img src="https://raw.githubusercontent.com/Ali-Asadi-Dev/tamdid-android/main/docs/screenshots/android-en-calendar.png" width="172" alt="Tamdid renewal calendar on Android"></a>
</p>

## Open source

[TensorPass AI Connect · PR #305](https://github.com/tensorpass/aiconnect/pull/305) — Updated wallet setup instructions in five languages and added a browser regression test for iPad Safari identifying itself as a Mac. Merged into main.

Open to remote work and relocation. [Get in touch](mailto:asadi.0241@gmail.com).
