# Predictive DocV SDK React Native v5

The Predictive Document Verification (DocV) SDK for React Native is a React Native wrapper that allows you to use the DocV SDK for Android and iOS in your React Native application. 

>Note: This guide describes the RiskOS™ integration. If you are an existing ID+ customer, see [Existing ID+ customers](#existing-id-customers).

>Note: Document verification services will be disabled for older SDK versions soon. All SDK integrations must be updated to version **5.0.0 or later** to meet compliance requirements.

This repository also contains `SampleApp/`, a runnable React Native demo app that integrates the wrapper. See [Running Tests and Verifying the Sample App](#running-tests-and-verifying-the-sample-app) for how it is verified.

## External Dependencies

The SDK and the sample app depend on the following external services at runtime. Except where a row says otherwise, none are optional: document verification cannot complete without them.

| Dependency | Type | Used for |
|---|---|---|
| **RiskOS Evaluation API** — `POST https://riskos.socure.com/api/evaluation` (sandbox: `https://riskos.sandbox.socure.com/api/evaluation`) | Third-party API (Socure) | Creates the evaluation that issues the `docVTransactionToken` the SDK requires to start a session, and returns the verification results. Called from **your backend**, not from the app, with a RiskOS API key. See [Generate a transaction token](#generate-a-transaction-token-and-configure-the-capture-app) and [Receive the verification results](#receive-the-verification-results). |
| **Socure Capture App** — `https://verify.socure.com` | Socure hosted service | The document capture and upload flow the SDK drives. Its per-transaction URL is returned in the `SocureDocRequest` enrichment of the evaluation response. Flow customization is configured in RiskOS via `use_case_key`. |
| **Socure Digital Intelligence (Device Risk) service** | Third-party API (Socure) | Device and behavioral telemetry collected by the bundled Digital Intelligence SDK. Produces the `deviceSessionToken` returned on success. Required for all DocV v5 integrations. |
| **RiskOS** — `https://riskos.socure.com` (sandbox: `https://riskos.sandbox.socure.com`) | Socure console | Source of the RiskOS API key and the SDK key (`publicKey`), the DocV workflow, webhooks, optional IP allowlisting, and Capture App flow configuration. |
| **Socure Document Request API, ID+ API and Admin Dashboard** — `https://service.socure.com`, `https://developer.socure.com` | Third-party API and console (Socure) | Existing ID+ integrations only. See [Existing ID+ customers](#existing-id-customers). |
| **Device camera and network access** | Device capability | Capturing identity documents and uploading them. The SDK requests camera permission on first launch. |

The following are required to **build** the project, but are not runtime dependencies of the shipped app:

| Dependency | Used for |
|---|---|
| npm registry — `@socure-inc/docv-react-native` | The React Native wrapper package. |
| Swift Package Manager — [`socure-docv-sdk-ios`](https://github.com/socure-inc/socure-docv-sdk-ios) | iOS native SDKs (`SocureDocV`, plus [`DeviceRisk`](https://github.com/socure-inc/socure-sigmadevice-sdk-ios) transitively). Declared by the wrapper's podspec via `spm_dependency` and linked by the app target. Socure's CocoaPods distribution was deprecated in November 2026. Requires reachable `github.com/socure-inc` **and** `sdk.socure.com` at package-resolution time — the package manifests are on GitHub, the `.xcframework` binaries are downloaded from `sdk.socure.com`. |
| CocoaPods CDN — React Native pods | React Native's iOS core and the `socure-docv-react-native` wrapper pod. The DocV SDK itself is **not** a pod. |
| Socure Maven repository — `https://sdk.socure.com` | Android native SDK (`com.socure.android:docv-capture`), and the iOS `.xcframework` binaries fetched by SPM. |
| Maven Central / Google Maven | Android transitive dependencies. |

> **Note:** There is no database, queue, or object store in this project. The sample app holds no persistent state; all verification state lives in the Socure services above.

## Minimum Requirements

Before getting started, check that your development environment meets the following requirements:

**React Native**

- React Native CLI. See the [React Native docs](https://reactnative.dev/docs/environment-setup) for instructions on how to set up your development environment. 

**iOS**

- Xcode version 16.1+
- Support for iOS 15 and later
- The DocV iOS SDK is resolved with **Swift Package Manager**, not CocoaPods. This needs
  wrapper version **5.5.1 or later** (5.5.0 and earlier resolved the SDK through the
  now-deprecated `SocureDocV` / `SocureDeviceRisk` pods), and it relies on React Native's
  `spm_dependency` podspec helper, present in all supported React Native versions (0.79.0+).
- Keep the default static pod linkage. `USE_FRAMEWORKS=dynamic` is not supported.

**Android**

- Android SDK Version 23 (OS Version 6) and later
- Android SDK is compiled with `compileSdkVersion 36` and Java 17

## Getting started

Before you begin, complete the following:

- Configure a DocV workflow and decision logic in [RiskOS DocV setup](https://help.socure.com/riskos/docs/docv-riskos-setup). The Evaluation endpoint cannot return a transaction token until DocV is set up in your workflow.
- Get a valid API key and SDK key from the **API & SDK Keys** page of the **Developer Workbench** in RiskOS ([Sandbox](https://riskos.sandbox.socure.com/developers/key-management), [Production](https://riskos.socure.com/developers/key-management)). Use the API key to authenticate API requests from your backend, and the SDK key to initialize and authenticate the DocV SDK. Keys are specific to an environment. For details, see [Authentication](https://help.socure.com/riskos/docs/integration-guide-authentication).
- (Optional) Add your IP address to the [allowlist](https://help.socure.com/riskos/docs/ip-filtering) in RiskOS.

Then complete the steps in the following sections:  

- [Install the React Native wrapper with NPM](#install-the-react-native-wrapper-with-npm)
- [Configure your iOS or Android app](#configure-your-ios-or-android-app)
- [Generate a transaction token and configure the Capture App](#generate-a-transaction-token-and-configure-the-capture-app)
- [Import and launch the SDK](#import-and-launch-the-sdk)
- [Receive the verification results](#receive-the-verification-results)

For the full RiskOS guides, see [React Native (iOS)](https://help.socure.com/riskos/docs/react-native-ios) and [React Native (Android)](https://help.socure.com/riskos/docs/react-native-android) in the RiskOS documentation.

## Install the React Native wrapper with NPM

In your React Native project, install the DocV React Native wrapper by running the following NPM command:

```
npm install @socure-inc/docv-react-native
```

## Configure your iOS or Android app

Your React Native project needs to access the DocV iOS or Android SDKs through the React Native wrapper. Follow the instructions in the drop down menus below to integrate the DocV SDK into your iOS or Android app. 

<br />

<details>
  <summary><b>Integrate with the DocV iOS SDK</b></summary>

<br />

### Configure your iOS app

The iOS integration uses two package managers:

- **Swift Package Manager** supplies the DocV iOS SDK itself (`SocureDocV`, plus `DeviceRisk` transitively). Socure deprecated its CocoaPods distribution in November 2026, so the SDK is no longer a pod and must not be added to your `Podfile`.
- **CocoaPods** supplies React Native's iOS core and the `socure-docv-react-native` wrapper pod. If you do not already have the CocoaPods tool installed, see the [CocoaPods Getting Started guide](https://guides.cocoapods.org/using/getting-started.html#installation).

After `pod install`, you must also link the Swift package product from your **app target** — see [Add the DocV iOS SDK Swift package](#add-the-docv-ios-sdk-swift-package) below. `SampleApp/` already has this committed in its `.xcodeproj`.

#### Add project dependencies

In your root project folder, open your Podfile with a text editor and specify the following project dependencies:

- Make sure the deployment target is iOS 15 or later. On React Native 0.79 the standard `platform :ios, min_ios_version_supported` already resolves to 15.1, so no change is needed; otherwise set `platform :ios, '15.0'` explicitly.
- Add the line `pod 'socure-docv-react-native', :path => '../node_modules/@socure-inc/docv-react-native'` inside your app target.

Once completed, your Podfile should look like the following example. This is the Podfile used by `SampleApp/` in this repository, so it is known to build:

```ruby {8,69}
# Resolve react_native_pods.rb with node to allow for hoisting
require Pod::Executable.execute_command('node', ['-p',
  'require.resolve(
    "react-native/scripts/react_native_pods.rb",
    {paths: [process.argv[1]]},
  )', __dir__]).strip

platform :ios, min_ios_version_supported
prepare_react_native_project!

linkage = ENV['USE_FRAMEWORKS']
if linkage != nil
  Pod::UI.puts "Configuring Pod with #{linkage}ally linked Frameworks".green
  use_frameworks! :linkage => linkage.to_sym
end

target 'DocVReactNativeSample' do
  config = use_native_modules!

  use_react_native!(
    :path => config[:reactNativePath],
    # An absolute path to your application root.
    :app_path => "#{Pod::Config.instance.installation_root}/.."
  )

  post_install do |installer|
    # https://github.com/facebook/react-native/blob/main/packages/react-native/scripts/react_native_pods.rb#L197-L202
    react_native_post_install(
      installer,
      config[:reactNativePath],
      :mac_catalyst_enabled => false,
      # :ccache_enabled => true
    )

    # fmt fails under Xcode 26+ Clang (consteval FMT_STRING). base.h redefines
    # FMT_USE_CONSTEVAL unconditionally, so patch it to honor an external value,
    # then force it off below. Toolchain workaround; idempotent. Unrelated to
    # socure-docv-react-native.
    fmt_base = File.join(installer.sandbox.root, 'fmt', 'include', 'fmt', 'base.h')
    if File.exist?(fmt_base)
      src = File.read(fmt_base)
      # Turn the chain's opening `#if` into an `#elif` behind our own branch.
      original_open = "#if !defined(__cpp_lib_is_constant_evaluated)\n#  define FMT_USE_CONSTEVAL 0\n"
      patched_open  = "#if defined(FMT_USE_CONSTEVAL)\n// honor externally-provided value\n" \
                      "#elif !defined(__cpp_lib_is_constant_evaluated)\n#  define FMT_USE_CONSTEVAL 0\n"
      if src.include?(original_open)
        src = src.sub(original_open, patched_open)
        File.chmod(0644, fmt_base)  # pod headers are read-only
        File.write(fmt_base, src)
        Pod::UI.puts "[fmt] Patched base.h to honor pre-set FMT_USE_CONSTEVAL".green
      end
    end

    installer.pods_project.targets.each do |t|
      if ['fmt', 'glog'].include?(t.name)
        t.build_configurations.each do |c|
          defs = c.build_settings['GCC_PREPROCESSOR_DEFINITIONS'] || ['$(inherited)']
          defs = [defs] unless defs.is_a?(Array)
          defs.delete('FMT_USE_NONTYPE_TEMPLATE_ARGS=0')
          defs.delete('FMT_CONSTEVAL=')
          defs << 'FMT_USE_CONSTEVAL=0' unless defs.include?('FMT_USE_CONSTEVAL=0')
          c.build_settings['GCC_PREPROCESSOR_DEFINITIONS'] = defs
        end
      end
    end
  end

  pod 'socure-docv-react-native', :path => '../node_modules/@socure-inc/docv-react-native'
end
```

Replace `DocVReactNativeSample` with your own target name.

> **Why the `fmt` block?** React Native 0.79's bundled `fmt` dependency does not compile under Xcode 26 or later — the build fails with a `consteval` error in `fmt/format-inl.h`. This is a React Native toolchain issue, not a DocV one, and `fmt` is built before the wrapper, so the failure looks unrelated to where it comes from. Keep the workaround until you move to a React Native release that ships a newer `fmt`. On Xcode 16–25 it is a harmless no-op.

#### Install the dependencies

Change the location of your working directory to the `ios` folder: 

```
cd ios
```

Install the Cocoapods dependencies by running the following command: 

```
pod install
```

> **Note:** Use `pod install` directly. If your project was generated from the React Native template it may contain a `Gemfile` pinning an old Ruby version (for example `ruby '2.7.4'`), in which case `bundle exec pod install` aborts with `Bundler::RubyVersionMismatch` on a modern Ruby. This is the case for `SampleApp/` in this repository.

#### Use the CocoaPods-generated `.xcworkspace` file

The CocoaPods installation command generates a `.xcworkspace` file with all the dependencies configured. To continue with the installation, complete the following: 

- Close Xcode and then open your project's `.xcworkspace` file to launch Xcode. From now on, use the `.xcworkspace` to open your project. 
- Check that your deployment target is set to iOS 15 or later. 

#### Add the DocV iOS SDK Swift package

`pod install` resolves the `SocureDocV` Swift package and exposes it to the wrapper's
pod target, which is enough to *compile*. To also get `SocureDocV.framework` and
`DeviceRisk.framework` **embedded into your `.app`**, the package product must be
linked by your app target. Without this the app builds successfully but crashes on
launch with `dyld: Library not loaded: @rpath/SocureDocV.framework/SocureDocV`.

Do this once, in the `.xcworkspace`:

1. Select your project in the Project navigator, then select your **app target**.
2. Open the **General** tab and find **Frameworks, Libraries, and Embedded Content**.
3. Click **+**, then **Add Other… → Add Package Dependency…**.
4. Enter `https://github.com/socure-inc/socure-docv-sdk-ios`, choose **Exact Version**
   and enter the version the wrapper pins — **5.7.1** for wrapper 5.5.1–5.5.2. Select
   **Add Package**.
5. Select the **SocureDocV** product and add it to your app target.

The authoritative pin is the `spm_dependency` block in the wrapper's
`socure-docv-react-native.podspec`; read it from your installed copy so the two cannot
drift apart:

```bash
grep -A4 spm_dependency \
  SampleApp/node_modules/@socure-inc/docv-react-native/socure-docv-react-native.podspec
```

Matching it matters: the pod target and the app target resolve the same package, so a
mismatch surfaces as an SPM version-conflict error at build time.

Xcode embeds and signs Swift package products automatically, so there is no
**Embed & Sign** setting to change. `DeviceRisk` is resolved and embedded
transitively — do not add it yourself.

The result is stored in your `.xcodeproj` and survives later `pod install` runs.
`SampleApp/` in this repository already has it committed, along with the pinned
versions in `SampleApp/ios/DocVReactNativeSample.xcworkspace/xcshareddata/swiftpm/Package.resolved`.

> **Note:** keep the default static pod linkage. `USE_FRAMEWORKS=dynamic` is not
> supported by the wrapper.

##### Upgrading from wrapper 5.5.0 or earlier

`5.5.1` is the first release that resolves the iOS SDK through SPM; `5.5.0` and earlier
used the `SocureDocV` and `SocureDeviceRisk` CocoaPods. If you are moving up from one of
those:

- **Nothing to remove from your `Podfile`.** The SDK was never listed there — it arrived
  as a transitive dependency of the wrapper's podspec. `pod install` drops the two pods
  on its own, reporting `Removing SocureDocV` / `Removing SocureDeviceRisk`.
- **Do** add the app-target package reference described above. This is the one manual
  step, and skipping it is the failure mode called out at the top of this section: a
  clean build that crashes the instant it launches.
- Re-run `pod install` after bumping the wrapper, then build.

Going the other way, if you pin `5.5.0` or earlier, omit the app-target package
reference entirely and let the pods supply the SDK.

#### Request camera permissions

The DocV iOS SDK requires a device's camera permission to capture identity documents. Upon the first invocation of the SDK, the app will request camera permission from the consumer. If the app does not already use the camera, you must add the following to the app’s `Info.plist file`: 

| Key                                | Type   | Value                                                                                       |
|------------------------------------|--------|---------------------------------------------------------------------------------------------|
| Privacy - Camera Usage Description | String | "This application requires use of your camera in order to capture your identity documents." |


> **Note:** We recommend you check for camera permission before calling the SocureDocV SDK’s launch API. 

### Run the app

Using the command line, go to your root project folder and enter the following command to run the app: 

```
"react-native run-ios"
```

</details>

<details>
  <summary><b>Integrate with the DocV Android SDK</b></summary>

<br />
  
### Configure your Android app

For the Android app, add your project dependencies by going to the module level `build.gradle` file and making sure the `minSdkVersion` is set to at least 23 and the `compileSdkVersion` is set to at least 36. 

```kotlin {5,6,7}
buildscript {
              .....
            ext {
                 ....
                minSdkVersion = 23 
                compileSdkVersion = 36
                targetSdkVersion = 36
                .....
            }
}
```

> **Note:** `minSdkVersion` 23 is a hard floor, not a recommendation. The DocV Android SDK (`docv-capture`) declares `minSdkVersion 23` in its manifest, and the Digital Intelligence SDK raised its minimum from API 21 to 23 in version 4.12.0. A lower value fails the Android manifest merger.

### Camera permissions

The DocV Android SDK requires camera permission to capture identity documents. Upon the first invocation of the SDK, your app will request camera permission from the user.

> **Note:** We recommend you check for camera permissions before calling the Socure DocV SDK’s launch API. 

#### Required permissions

Ensure that your app manifest has been set up properly to request the following required permissions:

```
<uses-feature android:name="android.hardware.camera" />
<!-- Declare permissions -->
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

## Run the app

From the command line, go to your root project folder and enter the following command to run the app: 

```
react-native run-android
```

</details>

<br />

## Generate a transaction token and configure the Capture App

To initiate the verification process, generate a transaction token (`docvTransactionToken`) by calling the RiskOS Evaluation endpoint. We strongly recommend that customers generate this token via a server-to-server API call and then pass it to the DocV SDK to ensure the security of their API key and any data they send to Socure.

### Call the Evaluation endpoint

1. From your backend, make a `POST` request to the [`/api/evaluation`](https://help.socure.com/riskos/reference/postevaluation) endpoint. Use the endpoint for your environment:

| Environment | Endpoint                                           |
|-------------|----------------------------------------------------|
| Sandbox     | `https://riskos.sandbox.socure.com/api/evaluation` |
| Production  | `https://riskos.socure.com/api/evaluation`         |

Send your RiskOS API key as a Bearer token in the `Authorization` header. An empty `docv` object, as in the example below, starts the Capture App flow marked **Default** in RiskOS. To change the flow or the language, add a `config` object to `data.individual.docv` with the following optional fields:

| Parameter   | Required | Description                                                                                                                                                                                                                                                                                                                                                     |
|------------------|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `language`       | Optional     | Determines the [language package](https://help.socure.com/riskos/docs/language-options) for the UI text on the Capture App. If you send `auto` as the language parameter, the Capture App uses the device's default language as the language to display the Capture App.  <br/><br/> **Note**: Socure can quickly add support for new language requirements. For more information, contact [support@socure.com](mailto:support@socure.com). |
| `use_case_key`   | Optional     | Deploys a customized Capture App flow on a per-transaction basis. Replace the `customer_use_case_key` value with the name of the flow you created in [RiskOS](https://help.socure.com/riskos/docs/capture-app). <br/><br/> - If this field is empty, the Capture App will use the flow marked as **Default** in RiskOS. <br/> - If the value provided is incorrect, the SDK will return an `Invalid Request` error. |

```json
"docv": {
  "config": {
    "use_case_key": "customer_use_case_key",
    "language": "auto"
  }
}
```

The top-level `id` must be unique for each evaluation, because RiskOS treats a request with a reused `id` as a re-run. The `timestamp` must be in RFC 3339 format.

>Note: We recommend including as much consumer PII in `data.individual` as possible to return the most accurate results. For the complete server-to-server flow and the full `docv.config` payload for every flow type, see [DocV Integration](https://help.socure.com/riskos/docs/docv-sdk-integration) in the RiskOS documentation.

The following example creates an evaluation in production that uses the default flow. Replace `consumer_onboarding` with the name of your RiskOS workflow, and send a new `id` with each request. To test in sandbox, use the sandbox endpoint and sandbox keys.

```bash
curl --location 'https://riskos.socure.com/api/evaluation' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer YOUR_API_KEY' \
--data '{
  "workflow": "consumer_onboarding",
  "id": "a35404df-f57b-44db-823b-a9f22d5ea3dc",
  "timestamp": "2026-03-06T14:30:00.000Z",
  "data": {
    "individual": {
      "docv": {}
    }
  }
}'
```

2. When you receive the API response, collect the `docvTransactionToken` from the enrichment in the `data_enrichments` array whose `enrichment_provider` is `SocureDocRequest` (`data_enrichments[n].response.data.docvTransactionToken`). Pass it to the SDK as `docVTransactionToken`. Match on `enrichment_provider`, because `enrichment_name` can differ between workflows.

    Also store the `eval_id` in your backend. You need it to match the verification results to this evaluation in [Receive the verification results](#receive-the-verification-results).

```json
{
  "id": "a35404df-f57b-44db-823b-a9f22d5ea3dc",
  "workflow": "consumer_onboarding",
  "eval_id": "500c6b88-9f5c-4d62-9422-163a59a343fe",
  "decision": "REVIEW",
  "status": "ON_HOLD",
  "eval_status": "evaluation_paused",
  "data_enrichments": [
    {
      "enrichment_name": "SocureDocRequest",
      "enrichment_endpoint": "https://service.socure.com/api/5.0/documents/request",
      "enrichment_provider": "SocureDocRequest",
      "status_code": 200,
      "response": {
        "data": {
          "docvTransactionToken": "78d1c86d-03a3-4e11-b837-71a31cb44142",
          "eventId": "78d1c86d-03a3-4e11-b837-71a31cb44142",
          "qrcode": "data:image/png;base64,iVBO......K5CYII=",
          "url": "https://verify.socure.com/#/dv/78d1c86d-03a3-4e11-b837-71a31cb44142"
        },
        "referenceId": "aacdc975-0eb8-428d-9954-b42aab67f85f"
      }
    }
  ]
}
```

>Note: The `REVIEW` decision in this response is not the final decision. RiskOS pauses the evaluation (`ON_HOLD`, `evaluation_paused`) until the consumer completes the document capture, then resumes it and returns the final decision. See [Receive the verification results](#receive-the-verification-results). A paused evaluation returns HTTP `201` instead of `200`, so treat both status codes as success.

## Import and launch the SDK

The wrapper exposes two APIs. Use **`launchSocureDocVWithPromise`** for new integrations and any app running React Native 0.79+. Use **`launchSocureDocV`** if your codebase already uses callbacks or you need to support older React Native versions.

>Note: Existing ID+ customers use the SDK key from Admin Dashboard and the `docVTransactionToken` from the Document Request endpoint. See [Existing ID+ customers](#existing-id-customers).

### Option A: Promise-based API (recommended)

The Promise-based API is the recommended approach for New Architecture apps. It uses `async/await` and standard JavaScript error handling.

1. Import `launchSocureDocVWithPromise`:

```jsx
import { launchSocureDocVWithPromise } from "@socure-inc/docv-react-native";
```

2. Call `launchSocureDocVWithPromise` inside an `async` function:

```jsx
try {
  const result = await launchSocureDocVWithPromise(
    "docVTransactionToken",
    "SOCURE_SDK_KEY",
    false // useSocureGov
  );
  console.log("Success:", result.deviceSessionToken);
} catch (error) {
  console.log("Error code:", error.code);
  console.log("Error message:", error.message);
}
```

#### `launchSocureDocVWithPromise` Parameters

| Parameter | Type | Description |
|---|---|---|
| `docVTransactionToken` | String | The transaction token from the `SocureDocRequest` enrichment of the [`/api/evaluation`](https://help.socure.com/riskos/reference/postevaluation) response. See [Call the Evaluation endpoint](#call-the-evaluation-endpoint). Required to initiate the document verification session. |
| `publicKey` | String | The unique SDK key from the **API & SDK Keys** page of the **Developer Workbench** in RiskOS ([Sandbox](https://riskos.sandbox.socure.com/developers/key-management), [Production](https://riskos.socure.com/developers/key-management)) used to authenticate the SDK. |
| `useSocureGov` | Boolean | Set to `true` to use the GovCloud environment. Defaults to `false`. Applicable only to customers provisioned in the SocureGov environment. |

**Returns:** `Promise<DocVResult>` — resolves with `{ deviceSessionToken: string }` on success, or rejects with an error object containing `code` and `message` on failure.

---

### Option B: Callback-based API (legacy)

The callback-based API is preserved for backward compatibility. Existing integrations do not require any code changes.

1. Import `launchSocureDocV`:

```jsx
import { launchSocureDocV } from "@socure-inc/docv-react-native";
```

2. Call `launchSocureDocV` to initiate the Socure DocV SDK:

```jsx
launchSocureDocV(
  "docVTransactionToken",
  "SOCURE_SDK_KEY",
  false, // useSocureGov
  onSuccess,
  onError
);
```

#### `launchSocureDocV` Parameters

| Parameter | Type | Description |
|---|---|---|
| `docVTransactionToken` | String | The transaction token from the `SocureDocRequest` enrichment of the [`/api/evaluation`](https://help.socure.com/riskos/reference/postevaluation) response. See [Call the Evaluation endpoint](#call-the-evaluation-endpoint). Required to initiate the document verification session. |
| `publicKey` | String | The unique SDK key from the **API & SDK Keys** page of the **Developer Workbench** in RiskOS ([Sandbox](https://riskos.sandbox.socure.com/developers/key-management), [Production](https://riskos.socure.com/developers/key-management)) used to authenticate the SDK. |
| `useSocureGov` | Boolean | Set to `true` to use the GovCloud environment. Defaults to `false`. Applicable only to customers provisioned in the SocureGov environment. |
| `onSuccess` | Function | A callback function invoked when the flow completes successfully. |
| `onError` | Function | A callback function invoked when the flow fails. |

> **New Architecture note:** Under React Native New Architecture, `launchSocureDocV` automatically routes through the TurboModule promise API and bridges the result back to your `onSuccess` / `onError` callbacks. No code changes are required.

## Handle response callbacks

### Success response

When the consumer successfully completes the verification flow and the captured images are uploaded to Socure's servers, the SDK returns a `DocVResult` object containing a device session token.

**Promise API** — the `Promise` resolves with:

```javascript
{
  deviceSessionToken: 'eyJraWQiOiJmMzRiN2YiLCJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9...'
}
```

**Callback API** — the `onSuccess` callback receives the same object:

```javascript
{
  deviceSessionToken: 'eyJraWQiOiJmMzRiN2YiLCJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9...'
}
```

The `deviceSessionToken` can be used to access device risk details for the specific session.

### `onError` response

The `onError` callback (and Promise rejection) is triggered when the DocV SDK encounters an error or when the consumer exits the flow without completing it.

**Promise API** — the `Promise` rejects with a JavaScript `Error`-like object. Access `error.code` and `error.message`:

```javascript
try {
  const result = await launchSocureDocVWithPromise(token, key, false);
} catch (error) {
  console.log(error.code);    // e.g. "ERR_USER_CANCELED"
  console.log(error.message); // e.g. "Scan canceled by the user"
}
```

**Callback API** — the `onError` callback receives an object with the following shape:

```javascript
{
  code: 'ERR_USER_CANCELED',
  error: 'Scan canceled by the user',
  deviceSessionToken: 'eyJraWQiOiJmMzRiN2YiLCJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9...'
}
```

> **Migration note:** The `error` field (human-readable message string) is preserved from previous versions. The new `code` field (machine-readable constant) was added in this release to enable reliable programmatic error handling without string matching.

#### Error reference

The following errors may be returned by the Socure DocV SDK:

| `code` | `error` message | Description |
|---|---|---|
| `ERR_NO_INTERNET` | `"No internet connection"` | Device has no network connectivity. |
| `ERR_SESSION_INITIATION` | `"Failed to initiate the session"` | The SDK could not start a verification session with Socure servers. |
| `ERR_CAMERA_PERMISSION` | `"Permissions to open the camera declined by the user"` | The user denied camera access. |
| `ERR_CONSENT_DECLINED` | `"Consent declined by the user"` | The user declined the consent screen. |
| `ERR_GUARDIAN_CONSENT_DECLINED` | `"Consent declined by the guardian"` | The guardian declined consent on behalf of a minor. |
| `ERR_UPLOAD_FAILURE` | `"Failed to upload the documents"` | Captured images could not be uploaded. |
| `ERR_INVALID_TOKEN` | `"Invalid transaction token"` | The `docVTransactionToken` is missing, malformed, or already used. |
| `ERR_INVALID_KEY` | `"Invalid or missing SDK key"` | The `publicKey` (SDK key) is invalid or was not provided. |
| `ERR_SESSION_EXPIRED` | `"Session expired"` | The verification session timed out before completion. |
| `ERR_USER_CANCELED` | `"Scan canceled by the user"` | The user dismissed the capture flow before completing it. |
| `ERR_NO_ACTIVITY` | `"App activity is null"` | Android only — the host `Activity` was not available when the SDK attempted to launch. |
| `ERR_NO_DATA` | `"No result data returned from SDK"` | Android only — the SDK activity returned without data. |
| `ERR_NO_VIEW_CONTROLLER` | `"Failed to get root view controller"` | iOS only — the root `UIViewController` could not be resolved. |
| `ERR_ALREADY_IN_PROGRESS` | `"A DocV session is already in progress"` | A previous call has not yet resolved. Wait for it to complete before launching again. |
| `ERR_UNKNOWN` | `"Unknown error"` | An unrecognized error occurred. |

## Receive the verification results

After the consumer finishes the document capture and upload process, RiskOS resumes the paused evaluation and produces the final decision. The SDK's success result (`deviceSessionToken`) only confirms that the images were uploaded. It does not contain the verification decision. Get the results from RiskOS in one of these ways:

- **Webhook (recommended)**: In RiskOS, go to **Developer Workbench > Webhooks** and subscribe to the `evaluation_completed` and `case_notes_added` events. RiskOS sends `evaluation_completed` when the evaluation finishes, and `case_notes_added` as the consumer progresses through the capture. The DocV verification results are in the `data_enrichments` array of the payload. For endpoint setup, see [Configure Webhooks in RiskOS](https://help.socure.com/riskos/docs/webhooks).
- **GET request**: From your backend, call the [`/api/evaluation/{eval_id}`](https://help.socure.com/riskos/reference/getevaluation) endpoint with the `eval_id` that you stored in [Call the Evaluation endpoint](#call-the-evaluation-endpoint). Use this method if you cannot host a webhook endpoint, or to reconcile a missed webhook.

```bash
curl --request GET \
--url 'https://riskos.socure.com/api/evaluation/YOUR_EVAL_ID' \
--header 'Authorization: Bearer YOUR_API_KEY'
```

Both methods return the same evaluation fields, in different places. The GET response returns them at the top level, as the `POST` response does. The webhook wraps them in a `data` object next to `event_type` and `event_id`, as in the example below. Match the `eval_id` to the evaluation that you stored, then route the consumer on the workflow `decision` (`ACCEPT`, `REJECT`, or `REVIEW`): `decision` in the GET response, `data.decision` in the webhook. Do not route on the nested DocV module decision (`documentVerification.decision.value`).

```json
{
  "event_type": "evaluation_completed",
  "event_id": "3b31289c-2d4a-4107-80bc-dda63031d5a0",
  "event_at": "2026-03-06T14:41:05Z",
  "data": {
    "eval_id": "500c6b88-9f5c-4d62-9422-163a59a343fe",
    "id": "a35404df-f57b-44db-823b-a9f22d5ea3dc",
    "workflow": "consumer_onboarding",
    "eval_status": "evaluation_completed",
    "decision": "ACCEPT",
    "status": "CLOSED",
    "data_enrichments": [
      {
        "enrichment_name": "Socure Document Verification",
        "enrichment_endpoint": "https://service.socure.com/api/5.0/documents/verify",
        "enrichment_provider": "Socure",
        "status_code": 200,
        "response": {
          "referenceId": "ed6a5077-b272-4a75-8c21-b284e10927cd",
          "documentVerification": {
            "decision": {
              "name": "standard",
              "value": "accept"
            },
            "reasonCodes": [
              "I831",
              "I836"
            ],
            "documentType": {
              "type": "Drivers License",
              "country": "USA",
              "state": "NY"
            }
          }
        }
      }
    ]
  }
}
```

For the full payload, the `case_notes_added` progress events, and decision handling, see [Receive DocV Results](https://help.socure.com/riskos/docs/docv-receive-results) in the RiskOS documentation.

## Existing ID+ customers

This section is only for existing customers who integrated DocV through ID+. If you are starting a new integration, follow the RiskOS steps above.

For ID+ integrations, use the steps below instead of the RiskOS prerequisites in [Getting started](#getting-started), [Generate a transaction token and configure the Capture App](#generate-a-transaction-token-and-configure-the-capture-app), and [Receive the verification results](#receive-the-verification-results). Installing, configuring, and launching the SDK are the same for both integrations.

### ID+ prerequisites

- Get a valid [ID+ key from Admin Dashboard](https://developer.socure.com/docs/admin-dashboard/developers/id-plus-keys) to authenticate API requests.
- Get a valid [SDK key from Admin Dashboard](https://developer.socure.com/docs/admin-dashboard/developers/sdk-keys) to initialize and authenticate the DocV SDK.
- Add your IP address to the [allowlist in Admin Dashboard](https://developer.socure.com/docs/admin-dashboard/developers/allowlist).

### Generate a transaction token with the Document Request endpoint

1. From your backend, make a `POST` request to the [`/documents/request`](https://developer.socure.com/reference#tag/Predictive-Document-Verification/operation/DocumentRequestV5) endpoint specifying the following information in the `config` object:

| Parameter   | Required | Description                                                                                                                                                                                                                                                                                                                                                     |
|------------------|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `language`       | Optional     | Determines the language package for the UI text on the Capture App. Possible values are: <br/><br/> - Arabic: `ar` <br/> - Armenian: `hy` <br/> - Bengali: `bn` <br/> - Brazilian Portuguese: `pt-br` <br/> - Chinese (Simplified): `zh-cn` <br/> - Chinese (Traditional): `zh-tw` <br/> - English: `en` <br/> - French: `fr` <br/> - Haitian Creole: `ht` <br/> - Italian: `it` <br/> - Korean: `ko` <br/> - Polish: `pl-PL` <br/> - Russian: `ru` <br/> - Spanish (EU): `es` <br/> - Tagalog: `tl` <br/> - Urdu: `ur` <br/> - Vietnamese: `vi` <br/><br/> **Note**: Socure can quickly add support for new language requirements. For more information, contact [support@socure.com](mailto:support@socure.com). |
| `useCaseKey`     | Optional     | Deploys a customized Capture App flow on a per-transaction basis. Replace the `customer_use_case_key` value with the name of the flow you created in [Admin Dashboard](https://developer.socure.com/docs/sdks/docv/capture-app/customize-capture-app). <br/><br/> - If this field is empty, the Capture App will use the flow marked as **Default** in Admin Dashboard. <br/> - If the value provided is incorrect, the SDK will return an `Invalid Request` error. |

>Note: We recommend including as much consumer PII in the body of the request as possible to return the most accurate results.

```bash
curl --location 'https://service.socure.com/api/5.0/documents/request' \
--header 'Content-Type: application/json' \
--header 'Authorization: SocureApiKey a182150a-363a-4f4a-xxxx-xxxxxxxxxxxx' \
--data '{
  "config": {
    "useCaseKey": "customer_use_case_key", 
    ...
  },
  "firstName": "Dwayne",
  "surName": "Denver",
  "dob": "1975-04-02",
  "mobileNumber": "+13475550100",
  "physicalAddress": "200 Key Square St",
  "physicalAddress2": null,
  "city": "Brownsville",
  "state": "TN",
  "zip": "38012",
  "country": "US"
}'
```

2. When you receive the API response, collect the `docvTransactionToken`. This value is required to initialize the DocV SDK and fetch the DocV results.

```json
{
  "referenceId": "123ab45d-2e34-46f3-8d17-6f540ae90303",
    "data": {
      "eventId": "acdf5b1a-c96b-4ed8-92b9-59471397d04a",
      "customerUserId": "121212",
      "docvTransactionToken" : "acdf5b1a-c96b-4ed8-92b9-59471397d04a", 
      "qrCode": "data:image/png;base64,iVBO......K5CYII=",
      "url": "https://verify.socure.com/#/dv/acdf5b1a-c96b-4ed8-92b9-59471397d04a"
    }
}
```

### Fetch the verification results with ID+

When the consumer successfully completes the document capture and upload process, call the ID+ endpoint to fetch the results. See the [API Reference documentation](https://developer.socure.com/reference#tag/ID+/operation/ID+) on DevHub for more information.

## Running Tests and Verifying the Sample App

### Automated tests

**The sample app in `SampleApp/` has no automated test suite.** It is a manual integration demo, and it is verified by running it against the real Socure services as described below.

`SampleApp/package.json` carries `test` and `lint` scripts inherited from the React Native project template, but neither is functional as shipped:

| Command | Current result |
|---|---|
| `yarn test` | Exits **1** — Jest reports `No tests found` (no `__tests__` directory or `*.test.*` files exist). |
| `yarn lint` | Exits **2** — ESLint finds no configuration file in the project or its ancestors. |

Treat these as unimplemented rather than failing. Do not gate CI on them until test files and an ESLint config are added.

Automated tests for the JavaScript API surface live in the **wrapper package repository**, not here. In a checkout of `@socure-inc/docv-react-native`:

```bash
yarn test        # Jest — 14 tests covering launchSocureDocV / launchSocureDocVWithPromise
yarn typescript  # tsc type check
yarn lint        # ESLint
```

Those cover argument forwarding to the TurboModule, promise resolution and rejection, and the "package not linked" error path.

### Verifying the sample app manually

This is the actual verification procedure for this repository. Each step has a check that must pass before continuing.

**1. Install dependencies**

```bash
cd SampleApp
yarn install
cd ios && pod install && cd ..
```

Confirm the wrapper resolved from the npm registry rather than a local checkout — a symlink here means you are not testing the published package:

```bash
ls -ld node_modules/@socure-inc/docv-react-native   # must be a directory, not a symlink
grep '"version"' node_modules/@socure-inc/docv-react-native/package.json
```

**2. Build**

```bash
yarn ios        # or: npx react-native run-ios
```

Expect `BUILD SUCCEEDED`. For Android, use `yarn android`.

**3. Confirm the iOS SDK came from SPM and is embedded**

`BUILD SUCCEEDED` alone does not prove the iOS integration is sound — a missing
app-target package reference compiles and links cleanly, then fails at launch. Check all
three of the following.

The two Socure pods must be **absent** — their presence means the SDK is still arriving
through CocoaPods:

```bash
ls ios/Pods | grep -i socure        # expect no output
```

SPM must have resolved both packages:

```bash
python3 -c "import json;[print(p['identity'],p['state']['version']) for p in json.load(open('ios/DocVReactNativeSample.xcworkspace/xcshareddata/swiftpm/Package.resolved'))['pins']]"
# expect: socure-docv-sdk-ios 5.7.1
#         socure-sigmadevice-sdk-ios 4.11.0
```

And both frameworks must be embedded in the built app:

```bash
APP=$(ls -dt ~/Library/Developer/Xcode/DerivedData/DocVReactNativeSample-*/Build/Products/Debug-iphonesimulator/DocVReactNativeSample.app | head -1)
stat -f '%Sm  %N' "$APP"     # check this timestamp is from the build you just ran
ls "$APP/Frameworks"
# expect: DeviceRisk.framework, SocureDocV.framework (plus hermes.framework)
```

Check that timestamp before trusting the result. A `DerivedData` directory left over from
an older build is easy to mistake for the current one, and a pre-SPM bundle is especially
misleading: it contains `SocureDocV.framework` but no `DeviceRisk.framework`, because the
old `SocureDocV` pod embedded its own framework. `ls -dt` sorts newest-first to make the
common case right, but it cannot tell you whether the newest build is *yours*.

If `SocureDocV.framework` is missing, the app-target package reference was not added — see
[Add the DocV iOS SDK Swift package](#add-the-docv-ios-sdk-swift-package). If
`DeviceRisk.framework` is missing but `SocureDocV.framework` is present, you are almost
certainly looking at a stale pre-SPM bundle rather than a broken build.

**4. Confirm the JavaScript bundle resolves**

With Metro running (`yarn start`), in a second shell:

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  "http://localhost:8081/index.bundle?platform=ios&dev=true&minify=false"
```

Expect `200`. A `500` with *"Unable to resolve module @socure-inc/docv-react-native"* means the dependency is not installed correctly.

**5. Launch and drive the app**

The app renders two buttons, **Launch Socure DocV (Callback)** and **Launch Socure DocV (Promise)**, which exercise the two public APIs. Tap each one.

**6. Interpret the result**

`App.js` ships placeholder credentials, so with an unmodified checkout the expected outcome is an **error**, not a success — and which error tells you whether the native bridge works:

| Result | Meaning |
|---|---|
| `ERR_INVALID_TOKEN` — *"Invalid transaction token"* | ✅ **Pass.** The call reached the native SDK, which rejected the placeholder token. This confirms the module is linked, the native bridge works, and the SDK initialized. |
| `ERR_INVALID_KEY` | ✅ Pass for bridge purposes — replace `yourSocureSdkKey` with a real SDK key. |
| `ERR_NO_VIEW_CONTROLLER` / `ERR_NO_ACTIVITY` | ❌ The bridge ran but could not resolve a host view controller or activity. |
| Red error screen, or *"doesn't seem to be linked"* | ❌ The native module was not registered. Re-run `pod install` and rebuild; this is a linking problem, not an SDK problem. |

**7. End-to-end verification with real credentials**

To verify the complete flow rather than just the bridge, generate a real transaction token per [Generate a transaction token and configure the Capture App](#generate-a-transaction-token-and-configure-the-capture-app), then replace both placeholders in `SampleApp/App.js`:

```javascript
const docVTransactionToken = 'your transaction token';
const yourSocureSdkKey = 'your socure sdk key';
```

A successful run completes the capture flow and returns a `deviceSessionToken`. To get the verification results, see [Receive the verification results](#receive-the-verification-results).

> **Note:** Each transaction token supports one capture session, so generate a new token for each run. If you turned on IP filtering in RiskOS, your IP address must be on the allowlist before the Evaluation endpoint accepts requests.


