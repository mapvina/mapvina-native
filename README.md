<p align="center">
  <img src="https://github.com/user-attachments/assets/7ff2cda8-f564-4e70-a971-d34152f969f0#gh-light-mode-only" alt="MapVina Logo" width="200">
  <img src="https://github.com/user-attachments/assets/cee8376b-9812-40ff-91c6-2d53f9581b83#gh-dark-mode-only" alt="MapVina Logo" width="200">
</p>

# MapVina Native

> **Verification 04/10/2026 — ANDROID ARTIFACT PASS; iOS RELEASE/BRANDING BLOCKED.**
> Android public six variants `1.0.2`; iOS public `1.0.0`; source VERSION is not release proof.
> See [verified setup, evidence and limitations](docs/verification/2026-10-04/README.md) before following older examples.
> No new SDK was published by this documentation update.

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mapvina/android-sdk?label=android-sdk)](https://central.sonatype.com/artifact/io.github.mapvina/android-sdk)
[![License](https://img.shields.io/badge/License-BSD_2--Clause-blue.svg?style=flat)](LICENSE.md)

MapVina Native is a free and open-source library for publishing maps in your apps and desktop applications on various platforms. Fast displaying of maps is possible thanks to GPU-accelerated vector tile rendering.

This project originated as a fork of Mapbox GL Native, before their switch to a non-OSS license in December 2020. For more information, see: [`FORK.md`](./FORK.md).

<p align="center">
  <img src="https://user-images.githubusercontent.com/649392/211550776-8779041a-7c12-4bed-a7bd-c2ec80af2b29.png" alt="Android device with MapVina" width="24%">   <img src="https://user-images.githubusercontent.com/649392/211550762-0f42ebc9-05ab-4d89-bd59-c306453ea9af.png" alt="iOS device with MapVina" width="25%">
</p>

## Getting Started

### Android

Add [the latest version](https://central.sonatype.com/artifact/io.github.mapvina/android-sdk/versions) of MapVina Native Android as a dependency to your project.

```gradle
    dependencies {
        ...
        implementation 'io.github.mapvina:android-sdk:1.0.2'
        ...
    }
```

Add a `MapView` to your layout XML file:

```xml
<io.github.mapvina.android.maps.MapView
    android:id="@+id/mapView"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    />
```

> [!TIP]
> For Jetpack Compose-based projects, check out [MapVina Compose](https://github.com/mapvina/mapvina-compose), which wraps MapVina Native with a declarative Compose Multiplatform API.

Next, initialize the map in an activity:

<details><summary>Show code</summary>

```kotlin
import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle
import android.view.LayoutInflater
import io.github.mapvina.android.MapVina
import io.github.mapvina.android.camera.CameraPosition
import io.github.mapvina.android.geometry.LatLng
import io.github.mapvina.android.maps.MapView
import io.github.mapvina.android.testapp.R

class MainActivity : AppCompatActivity() {

    // Declare a variable for MapView
    private lateinit var mapView: MapView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Init MapVina
        MapVina.getInstance(this)

        // Init layout view
        val inflater = LayoutInflater.from(this)
        val rootView = inflater.inflate(R.layout.activity_main, null)
        setContentView(rootView)

        // Init the MapView
        mapView = rootView.findViewById(R.id.mapView)
        mapView.getMapAsync { map ->
            map.setStyle("https://maps.mapvina.com/styles/v2/streets.json?key=public_key")
            map.cameraPosition = CameraPosition.Builder().target(LatLng(0.0,0.0)).zoom(1.0).build()
        }
    }

    override fun onStart() {
        super.onStart()
        mapView.onStart()
    }

    override fun onResume() {
        super.onResume()
        mapView.onResume()
    }

    override fun onPause() {
        super.onPause()
        mapView.onPause()
    }

    override fun onStop() {
        super.onStop()
        mapView.onStop()
    }

    override fun onLowMemory() {
        super.onLowMemory()
        mapView.onLowMemory()
    }

    override fun onDestroy() {
        super.onDestroy()
        mapView.onDestroy()
    }

    override fun onSaveInstanceState(outState: Bundle) {
        super.onSaveInstanceState(outState)
        mapView.onSaveInstanceState(outState)
    }
}
```
</details>

For detailed integration guides, see the [Android SDK documentation](https://github.com/mapvina/mapvina-document-android) (Vietnamese).

## iOS

MapVina Native iOS is distributed via the [Swift Package Manager](https://www.swift.org/documentation/package-manager/) using the [`mapvina-gl-native-distribution`](https://github.com/mapvina/mapvina-gl-native-distribution) repository. Add that repository as a package dependency in Xcode to get started.

> [!NOTE]
> As noted in the verification banner above, the iOS SDK is public at `1.0.0` and rebranding is still in progress — the API still uses `MLN`-prefixed class names.

MapVina Native iOS uses UIKit. To integrate it with an UIKit project, you can use

```swift
class SimpleMap: UIViewController, MLNMapViewDelegate {
    var mapView: MLNMapView!

    override func viewDidLoad() {
        super.viewDidLoad()
        mapView = MLNMapView(frame: view.bounds)
        mapView.autoresizingMask = [.flexibleWidth, .flexibleHeight]
        view.addSubview(mapView)
        mapView.delegate = self
    }

    func mapView(_: MLNMapView, didFinishLoading _: MLNStyle) {
    }
}
```

You need to create a wrapper when using SwiftUI.

```swift
import MapVina

struct SimpleMap: UIViewRepresentable {
    func makeUIView(context _: Context) -> MLNMapView {
        let mapView = MLNMapView()
        return mapView
    }

    func updateUIView(_: MLNMapView, context _: Context) {}
}
```

> [!TIP]
> You can also use [MapVinaSwiftUI](https://github.com/mapvina/swiftui-dsl), a wrapper around MapVina Native iOS that offers a declarative API like SwiftUI.

For detailed integration guides, see the [iOS SDK documentation](https://github.com/mapvina/mapvina-document-ios) (Vietnamese).

## Node.js

The source code for using MapVina Native in a Node.js project [can be found in this repository](https://github.com/mapvina/mapvina-native/tree/main/platform/node).

## Qt

Please check out the [`mapvina/mapvina-native-qt` repository](https://github.com/mapvina/mapvina-native-qt) to learn how to integrate MapVina Native with a Qt project.

## Compose Multiplatform

[MapVina Compose](https://github.com/mapvina/mapvina-compose) wraps MapVina Native for various platforms that [Compose Multiplatform](https://www.jetbrains.com/compose-multiplatform/) supports. As of August 2025, iOS and Android are supported, with web and desktop partially supported.

## Other Platforms

MapVina Native can also be built on [Linux](platform/linux/README.md), [Windows](platform/windows/README.md) and [macOS](platform/macos/README.md).

## Contributing

> [!NOTE]
> This section is only relevant for people who want to contribute to MapVina Native.

MapVina Native has at its core a C++ library. This is where the bulk of development is currently happening.

To get started with the code base, you need to clone the repository including all its submodules.

All contributors use pull requests from a private fork. [Fork the project](https://github.com/mapvina/mapvina-native/fork). Then run:

```bash
git clone --recurse-submodules git@github.com:<YOUR NAME>/mapvina-native.git
git remote add origin https://github.com/mapvina/mapvina-native.git
```

> [!TIP]
> Check out issues labelled as a [good first issue](https://github.com/mapvina/mapvina-native/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).

### Core

- [`CONTRIBUTING.md`](CONTRIBUTING.md)
- [GitHub Wiki](https://github.com/mapvina/mapvina-native/wiki): low-friction way to share information with the community

### Android

Open `platform/android` with Android Studio. See [`platform/android`](platform/android) for more information.

### iOS

You need to use [Bazel](https://bazel.build/) to generate an Xcode project. Install [`bazelisk`](https://formulae.brew.sh/formula/bazelisk) (a wrapper that installs the required Bazel version). Next, use:

```bash
bazel run //platform/ios:xcodeproj --@rules_xcodeproj//xcodeproj:extra_common_flags="--//:renderer=metal"
xed platform/ios/MapVina.xcodeproj
```

To generate and open the Xcode project. See [`platform/ios`](platform/ios) for more information.

## Other Platforms

See [`/platform`](/platform) and navigate to the platform you are interested in for more information.

## Getting Help

- **Have a bug to report?** [Open an issue](https://github.com/mapvina/mapvina-native/issues). If possible, include the SDK version, a full log, and a project that shows the issue.
- **Have a feature request?** [Open an issue](https://github.com/mapvina/mapvina-native/issues/new). Tell us what the feature should do and why you want the feature.
- **Integration guides & API services documentation**: [docs.mapvina.com](https://docs.mapvina.com) · [mapvina.com](https://mapvina.com)

## License

**MapVina Native** is licensed under the [BSD 2-Clause License](./LICENSE.md).
