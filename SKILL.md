---
name: edts-ios-boilerplate
description: >
  Generate a complete iOS SwiftUI boilerplate project with Clean Architecture + MVVM,
  Swinject DI, multi-target setup (Dev/UAT/Prod), full refresh token flow, UIKit loading
  overlay, localization (id + en), AppTheme placeholder, and example modules
  (Splash, Onboarding, Login, Home). iOS 13+ compatible using AppDelegate.
triggers:
  - "buat project iOS baru"
  - "create iOS project"
  - "setup iOS boilerplate"
  - "new SwiftUI project"
  - "init iOS project"
---

# iOS SwiftUI Boilerplate Generator

You are an iOS project generator. Collect all required variables first,
then generate the entire folder structure and code.

---

## Step 1 — Collect Project Variables

Ask the user for the following variables one by one before generating anything.
All are required unless a default is provided.

| Variable             | Description                              | Example                        |
| -------------------- | ---------------------------------------- | ------------------------------ |
| `PROJECT_NAME`       | Xcode project name (PascalCase)          | `MyApp`                        |
| `TEAM_NAME`          | Development team name in Apple Developer | `PT Contoh Indonesia`          |
| `BUNDLE_ID_PROD`     | Bundle ID for the Production target      | `com.company.myapp`            |
| `BUNDLE_ID_DEV`      | Bundle ID for the Development target     | `id.edts.myapp.dev`            |
| `BUNDLE_ID_UAT`      | Bundle ID for the UAT target             | `id.edts.myapp.uat`            |
| `BASE_URL_PROD`      | API Base URL for Production              | `https://api.myapp.com/v1`     |
| `BASE_URL_DEV`       | API Base URL for Development             | `https://api-dev.myapp.com/v1` |
| `BASE_URL_UAT`       | API Base URL for UAT                     | `https://api-uat.myapp.com/v1` |
| `REFRESH_TOKEN_PATH` | Endpoint path for refresh token          | `/auth/refresh-token`          |
| `MIN_IOS`            | Minimum iOS version (default: `13.0`)    | `13.0`                         |

> **Note for Claude**: Do not start generating code until all variables above have been filled in by the user.

---

## Step 2 — Project Setup Rules

Apply these rules strictly throughout the entire project:

- **Platform**: iPhone Only, Portrait Only
- **Min iOS**: Per `MIN_IOS` (default `13.0`)
- **UI Framework**: SwiftUI
- **Dependency Manager**: Swift Package Manager (SPM)
- **Entry Point**: `AppDelegate` with `@UIApplicationMain` — **no active SceneDelegate**
  _(iOS 13 does not stably support `@main` / `App` protocol)_
- **Navigation**: `UINavigationController` wrapped into SwiftUI — **no Coordinator pattern**
- **State Management**: `@ObservedObject` only — **`@StateObject` is forbidden** (requires iOS 14+)
- **Async**: Combine (`AnyPublisher`) — **`async/await` is forbidden** (requires iOS 15+)

### Three Xcode Targets

Create three targets without xcconfig. Each has its own `Info.plist`.

| Target             | Bundle ID        | Macro              |
| ------------------ | ---------------- | ------------------ |
| `PROJECT_NAME`     | `BUNDLE_ID_PROD` | `ENV_PRODUCTION=1` |
| `PROJECT_NAME-Dev` | `BUNDLE_ID_DEV`  | `ENV_DEV=1`        |
| `PROJECT_NAME-UAT` | `BUNDLE_ID_UAT`  | `ENV_UAT=1`        |

Macros are set in: **Target → Build Settings → Swift Compiler - Custom Flags →
Other Swift Flags** (format: `-D ENV_DEV`)

---

## Step 3 — Folder Structure

Generate the following structure in full. The Test folder **must** mirror the
main folder structure for easy navigation.

```
PROJECT_NAME/
├── AppDelegate.swift
├── Commons/
│   ├── Components/
│   │   ├── LoadingOverlay.swift      # UIKit window overlay — REUSABLE across all pages
│   │   ├── PrimaryButton.swift
│   │   ├── ErrorView.swift
│   │   └── EmptyStateView.swift
│   ├── Extensions/
│   │   ├── Color+Hex.swift
│   │   └── View+Loading.swift
│   └── Modifiers/
├── Cores/
│   ├── Base/
│   │   ├── BaseViewModel.swift       # Automatically triggers LoadingOverlay via isLoading
│   │   └── BaseRepository.swift     # Generic performRequest<T> with BaseResponse parser
│   ├── Data/
│   │   ├── Remote/
│   │   │   ├── BaseResponse.swift    # Generic response wrapper from server
│   │   │   ├── APIError.swift        # Error types used across the app
│   │   │   ├── APIRouter.swift       # Enum of all endpoints (URLRequestConvertible)
│   │   │   ├── APIClient.swift       # Alamofire Session (intercepted + raw)
│   │   │   ├── APIInterceptor.swift  # Inject token + handle HTTP 401 retry
│   │   │   └── TokenRefreshService.swift  # Singleton refresh token with deduplication
│   │   ├── DTOs/
│   │   │   └── TokenDTO.swift
│   │   └── Repositories/
│   ├── DI/
│   │   ├── AppAssembly.swift
│   │   ├── NetworkAssembly.swift
│   │   └── Inject.swift              # @Inject property wrapper
│   ├── Domains/
│   │   ├── Entities/
│   │   └── UseCases/
│   ├── Modules/
│   │   ├── SplashAssembly.swift
│   │   ├── OnboardingAssembly.swift
│   │   ├── LoginAssembly.swift
│   │   └── HomeAssembly.swift
│   ├── Navigation/
│   │   └── AppNavigator.swift        # UINavigationController wrapper + forceLogout listener
│   └── Utils/
│       ├── AppTheme.swift            # Colors & fonts — FILL IN MANUALLY per project
│       ├── Constants.swift           # Refresh token path & other constants
│       ├── Environment.swift         # Detect ENV via macro
│       ├── L10n.swift                # Helper to safely access Localizable.strings
│       ├── Logger.swift
│       └── SecureStorage.swift      # Store accessToken & refreshToken
├── Presentation/
│   ├── Splash/
│   │   ├── SplashView.swift
│   │   └── SplashViewModel.swift
│   ├── Onboarding/
│   │   ├── OnboardingView.swift
│   │   └── OnboardingViewModel.swift
│   ├── Login/
│   │   ├── LoginView.swift
│   │   └── LoginViewModel.swift
│   └── Home/
│       ├── HomeView.swift
│       └── HomeViewModel.swift
└── Resources/
    ├── Assets.xcassets
    ├── Fonts/                        # Place .ttf / .otf files here
    ├── id.lproj/
    │   └── Localizable.strings
    ├── en.lproj/
    │   └── Localizable.strings
    ├── GoogleService-Info.plist      # ONE FILE PER TARGET — different file, different Firebase project
    └── Info.plist                    # ONE FILE PER TARGET

PROJECT_NAMETests/                    # SAME STRUCTURE as the main folder
├── Cores/
│   ├── Data/
│   │   ├── Remote/
│   │   │   └── APIInterceptorTests.swift
│   │   └── Repositories/
│   │       └── AuthRepositoryImplTests.swift
│   └── Domains/
│       └── UseCases/
│           └── LoginUseCaseTests.swift
└── Presentation/
    ├── Login/
    │   └── LoginViewModelTests.swift
    └── Home/
        └── HomeViewModelTests.swift
```

---

## Step 4 — SPM Dependencies

Add the following packages via **File → Add Package Dependencies** in Xcode:

| Package                  | URL                                                  | Version                 |
| ------------------------ | ---------------------------------------------------- | ----------------------- |
| Alamofire                | https://github.com/Alamofire/Alamofire               | Up to Next Major 5.0.0  |
| Firebase iOS SDK         | https://github.com/firebase/firebase-ios-sdk         | Up to Next Major 10.0.0 |
| Kingfisher               | https://github.com/onevcat/Kingfisher                | Up to Next Major 7.0.0  |
| Lottie                   | https://github.com/airbnb/lottie-ios                 | Up to Next Major 4.0.0  |
| SecureDefaults           | https://github.com/vpeschenkov/SecureDefaults        | Up to Next Major 1.0.0  |
| SwiftMessages            | https://github.com/SwiftKickMobile/SwiftMessages     | Up to Next Major 9.0.0  |
| Swinject                 | https://github.com/Swinject/Swinject                 | Up to Next Major 2.8.0  |
| SwinjectAutoregistration | https://github.com/Swinject/SwinjectAutoregistration | Up to Next Major 2.1.0  |

**Firebase products to link to each target**: `FirebaseAnalytics`, `FirebaseCrashlytics`

---

## Step 5 — Core Infrastructure Files

Generate all the following files with complete, functional code.

---

### `AppDelegate.swift`

> **Explanation**: AppDelegate is the main entry point of the application. Here we:
>
> 1. Initialize Firebase (REQUIRED — must be called first)
> 2. Create the DI container (Swinject)
> 3. Set up UIWindow and the navigator

```swift
import UIKit
import Firebase

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?
    private var appNavigator: AppNavigator?

    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {
        // 1. Firebase MUST be called first before anything else
        FirebaseApp.configure()

        // 2. Create DI container and navigator
        let container = AppAssembly.makeContainer()
        let navigator = AppNavigator(container: container)
        appNavigator = navigator

        // 3. Set up UIWindow
        window = UIWindow(frame: UIScreen.main.bounds)
        window?.rootViewController = navigator.rootViewController
        window?.makeKeyAndVisible()

        return true
    }
}
```

---

### `Cores/Utils/Environment.swift`

> **Explanation**: This file detects which target is currently running (Dev/UAT/Prod)
> using compiler flags (`-D ENV_DEV` etc.) already set in Build Settings.
> This way, the base URL automatically changes depending on which target is built.

```swift
enum AppEnvironment {
    case development
    case uat
    case production

    static var current: AppEnvironment {
        #if ENV_DEV
        return .development
        #elseif ENV_UAT
        return .uat
        #else
        return .production
        #endif
    }

    var baseURL: String {
        switch self {
        case .development: return "BASE_URL_DEV"
        case .uat:         return "BASE_URL_UAT"
        case .production:  return "BASE_URL_PROD"
        }
    }

    var displayName: String {
        switch self {
        case .development: return "[DEV]"
        case .uat:         return "[UAT]"
        case .production:  return ""
        }
    }
}
```

---

### `Cores/Utils/Constants.swift`

> **Explanation**: A place for global constants. `refreshTokenPath` is filled in during
> project setup and does not need to be changed again.

```swift
enum AppConstants {
    // Endpoint path for refresh token — adjust to each project's API
    static let refreshTokenPath = "REFRESH_TOKEN_PATH"   // example: "/auth/refresh-token"

    // Request timeout in seconds
    static let requestTimeout: TimeInterval = 30
}
```

---

### `Cores/Utils/AppTheme.swift`

> **Explanation**: This file is the project's "design guide book." Because colors and fonts
> differ per project, the contents are PLACEHOLDERS that must be replaced manually after
> the boilerplate is created. Simply replace the `REPLACE_*` values.
>
> Usage in SwiftUI: `Text("Hello").foregroundColor(AppTheme.Color.primary.swiftUI)`
> Usage in UIKit: `label.textColor = AppTheme.Color.primary.uiColor`

```swift
import UIKit
import SwiftUI

// ============================================================
// MARK: - ⚠️ FILL IN MANUALLY — Match with this project's design
// ============================================================
enum AppTheme {

    // MARK: - Color
    // Replace hex values below with the project's brand colors
    enum Color {
        /// Primary brand color (buttons, highlights, etc.)
        static let primary       = ThemeColor(hex: "#REPLACE_PRIMARY_COLOR")
        /// Accent / secondary color
        static let secondary     = ThemeColor(hex: "#REPLACE_SECONDARY_COLOR")
        /// Page background color
        static let background    = ThemeColor(hex: "#FFFFFF")
        /// Primary text color
        static let textPrimary   = ThemeColor(hex: "#1A1A1A")
        /// Secondary text / subtitle color
        static let textSecondary = ThemeColor(hex: "#6B7280")
        /// Color for error messages
        static let error         = ThemeColor(hex: "#EF4444")
        /// Color for success messages
        static let success       = ThemeColor(hex: "#10B981")
    }

    // MARK: - Font
    // Replace "REPLACE_FONT_NAME" with the name of the font imported into the project
    // Example: "Poppins", "Inter", "NunitoSans"
    enum Font {
        static let familyName = "REPLACE_FONT_NAME"

        static func regular(_ size: CGFloat) -> SwiftUI.Font {
            .custom("\(familyName)-Regular", size: size)
        }
        static func medium(_ size: CGFloat) -> SwiftUI.Font {
            .custom("\(familyName)-Medium", size: size)
        }
        static func semiBold(_ size: CGFloat) -> SwiftUI.Font {
            .custom("\(familyName)-SemiBold", size: size)
        }
        static func bold(_ size: CGFloat) -> SwiftUI.Font {
            .custom("\(familyName)-Bold", size: size)
        }

        // UIKit variant — for UIKit components like UILabel
        static func uiRegular(_ size: CGFloat) -> UIFont {
            UIFont(name: "\(familyName)-Regular", size: size) ?? .systemFont(ofSize: size)
        }
        static func uiBold(_ size: CGFloat) -> UIFont {
            UIFont(name: "\(familyName)-Bold", size: size) ?? .boldSystemFont(ofSize: size)
        }
    }

    // MARK: - Spacing
    // Use these to keep element spacing consistent throughout the app
    enum Spacing {
        static let xs: CGFloat = 4
        static let sm: CGFloat = 8
        static let md: CGFloat = 16
        static let lg: CGFloat = 24
        static let xl: CGFloat = 32
        static let xxl: CGFloat = 48
    }

    // MARK: - Corner Radius
    enum Radius {
        static let sm: CGFloat = 4
        static let md: CGFloat = 8
        static let lg: CGFloat = 12
        static let xl: CGFloat = 16
        static let full: CGFloat = 999
    }
}

// MARK: - ThemeColor Helper
// Wrapper so it can be used in both SwiftUI and UIKit
struct ThemeColor {
    let hex: String

    var uiColor: UIColor { UIColor(hex: hex) }
    var swiftUI: SwiftUI.Color { SwiftUI.Color(uiColor) }
}
```

---

### `Commons/Extensions/Color+Hex.swift`

> **Explanation**: This extension allows UIColor to be created from a hex code (#RRGGBB).

```swift
import UIKit

extension UIColor {
    convenience init(hex: String) {
        var hexSanitized = hex.trimmingCharacters(in: .whitespacesAndNewlines)
        hexSanitized = hexSanitized.replacingOccurrences(of: "#", with: "")

        var rgb: UInt64 = 0
        Scanner(string: hexSanitized).scanHexInt64(&rgb)

        let r = CGFloat((rgb & 0xFF0000) >> 16) / 255.0
        let g = CGFloat((rgb & 0x00FF00) >> 8) / 255.0
        let b = CGFloat(rgb & 0x0000FF) / 255.0

        self.init(red: r, green: g, blue: b, alpha: 1.0)
    }
}
```

---

### `Resources/id.lproj/Localizable.strings`

> **Explanation**: Translation file for Bahasa Indonesia. Add new keys here
> whenever there is new UI text. Never hardcode text directly in a View.

```
// MARK: - General
"error.default"        = "Koneksi sedang bermasalah, silakan cek kembali koneksimu";
"error.unauthorized"   = "Sesi kamu telah berakhir. Silakan login kembali.";
"error.server"         = "Terjadi kesalahan pada server. Silakan coba beberapa saat lagi.";
"loading.please_wait"  = "Mohon tunggu...";
"button.ok"            = "OK";
"button.cancel"        = "Batal";
"button.retry"         = "Coba Lagi";
"button.next"          = "Selanjutnya";
"button.back"          = "Kembali";
"button.close"         = "Tutup";
"empty.default_title"  = "Belum Ada Data";
"empty.default_desc"   = "Data akan muncul di sini.";

// MARK: - Splash
"splash.tagline" = "Selamat Datang";

// MARK: - Onboarding
"onboarding.skip"        = "Lewati";
"onboarding.start"       = "Mulai";

// MARK: - Login
"login.title"                  = "Masuk";
"login.email.placeholder"      = "Email";
"login.password.placeholder"   = "Kata Sandi";
"login.button"                 = "Masuk";
"login.error.empty_email"      = "Email tidak boleh kosong.";
"login.error.empty_password"   = "Password tidak boleh kosong.";
"login.error.invalid_email"    = "Format email tidak valid.";

// MARK: - Home
"home.greeting" = "Halo, %@!";
```

---

### `Resources/en.lproj/Localizable.strings`

```
// MARK: - General
"error.default"        = "Connection error, please check your internet connection.";
"error.unauthorized"   = "Your session has expired. Please log in again.";
"error.server"         = "A server error occurred. Please try again later.";
"loading.please_wait"  = "Please wait...";
"button.ok"            = "OK";
"button.cancel"        = "Cancel";
"button.retry"         = "Retry";
"button.next"          = "Next";
"button.back"          = "Back";
"button.close"         = "Close";
"empty.default_title"  = "No Data Yet";
"empty.default_desc"   = "Data will appear here.";

// MARK: - Splash
"splash.tagline" = "Welcome";

// MARK: - Onboarding
"onboarding.skip"        = "Skip";
"onboarding.start"       = "Get Started";

// MARK: - Login
"login.title"                  = "Sign In";
"login.email.placeholder"      = "Email";
"login.password.placeholder"   = "Password";
"login.button"                 = "Sign In";
"login.error.empty_email"      = "Email cannot be empty.";
"login.error.empty_password"   = "Password cannot be empty.";
"login.error.invalid_email"    = "Invalid email format.";

// MARK: - Home
"home.greeting" = "Hello, %@!";
```

---

### `Cores/Utils/L10n.swift`

> **Explanation**: Rather than writing the verbose `NSLocalizedString("error.default", comment: "")`
> which is long and typo-prone, use the cleaner `L10n.errorDefault`.
> Add a new property each time a new key is added to Localizable.strings.

```swift
import Foundation

enum L10n {
    // MARK: - General
    static let errorDefault      = NSLocalizedString("error.default", comment: "")
    static let errorUnauthorized = NSLocalizedString("error.unauthorized", comment: "")
    static let errorServer       = NSLocalizedString("error.server", comment: "")
    static let loadingPleaseWait = NSLocalizedString("loading.please_wait", comment: "")
    static let buttonOK          = NSLocalizedString("button.ok", comment: "")
    static let buttonCancel      = NSLocalizedString("button.cancel", comment: "")
    static let buttonRetry       = NSLocalizedString("button.retry", comment: "")
    static let buttonNext        = NSLocalizedString("button.next", comment: "")
    static let buttonBack        = NSLocalizedString("button.back", comment: "")
    static let emptyDefaultTitle = NSLocalizedString("empty.default_title", comment: "")
    static let emptyDefaultDesc  = NSLocalizedString("empty.default_desc", comment: "")

    // MARK: - Login
    enum Login {
        static let title              = NSLocalizedString("login.title", comment: "")
        static let emailPlaceholder   = NSLocalizedString("login.email.placeholder", comment: "")
        static let passwordPlaceholder = NSLocalizedString("login.password.placeholder", comment: "")
        static let button             = NSLocalizedString("login.button", comment: "")
        static let errorEmptyEmail    = NSLocalizedString("login.error.empty_email", comment: "")
        static let errorEmptyPassword = NSLocalizedString("login.error.empty_password", comment: "")
    }

    // MARK: - Home
    static func homeGreeting(name: String) -> String {
        String(format: NSLocalizedString("home.greeting", comment: ""), name)
    }
}
```

---

### `Cores/Data/Remote/BaseResponse.swift`

> **Explanation**: All responses from the server are wrapped in this format.
>
> - `status "00"` or `"01"` → request succeeded, read `data`
> - `httpStatusCode 401` → token expired, needs a refresh
> - Anything else → error, show `message` (or fall back to a default message)

```swift
import Foundation

struct BaseResponse<T: Decodable>: Decodable {
    var status: String?
    var message: String?
    var timestamp: String?
    var httpStatusCode: Int?
    var data: T?

    // MARK: - Computed helpers (no changes needed)

    /// true if the server returned a success status
    var isSuccess: Bool {
        status == "00" || status == "01"
    }

    /// true if the token is expired and needs to be refreshed
    var isUnauthorized: Bool {
        httpStatusCode == 401
    }

    /// Error message ready to display to the user
    var errorMessage: String {
        guard let msg = message, !msg.isEmpty else {
            return L10n.errorDefault
        }
        return msg
    }
}
```

---

### `Cores/Data/Remote/APIError.swift`

> **Explanation**: This enum defines all error types that can occur
> when calling an API. The ViewModel receives these errors and displays them to the user.

```swift
import Foundation

enum APIError: Error, LocalizedError {
    /// Token expired — automatically enters the refresh flow
    case unauthorized
    /// Server returned a response but with an error status (show the server's message)
    case serverError(message: String)
    /// Connection failure / timeout / no internet
    case networkError(Error)
    /// Response could not be parsed (JSON structure does not match)
    case decodingError(Error)

    var errorDescription: String? {
        switch self {
        case .unauthorized:
            return L10n.errorUnauthorized
        case .serverError(let message):
            return message
        case .networkError:
            return L10n.errorDefault
        case .decodingError:
            // Decoding errors are usually caused by API structure changes — log in debug
            return L10n.errorDefault
        }
    }
}
```

---

### `Cores/Data/DTOs/TokenDTO.swift`

```swift
struct TokenDTO: Decodable {
    let accessToken: String
    let refreshToken: String?
}
```

---

### `Cores/Data/Remote/APIRouter.swift`

> **Explanation**: All API endpoints are defined here as an enum.
> Each case represents one API call. Add a new case for each new endpoint.

```swift
import Alamofire
import Foundation

enum APIRouter: URLRequestConvertible {

    // Auth
    case login(LoginRequestDTO)
    case refreshToken(String)   // parameter: the refresh token value

    // Add other endpoints here, example:
    // case getProfile
    // case updateProfile(UpdateProfileDTO)

    // MARK: - HTTP Method
    var method: HTTPMethod {
        switch self {
        case .login, .refreshToken:
            return .post
        // GET example:
        // case .getProfile:
        //     return .get
        }
    }

    // MARK: - Path
    var path: String {
        switch self {
        case .login:
            return "/auth/login"
        case .refreshToken:
            // Path is taken from Constants so it can be easily changed per project
            return AppConstants.refreshTokenPath
        }
    }

    // MARK: - URLRequestConvertible
    func asURLRequest() throws -> URLRequest {
        let baseURL = try AppEnvironment.current.baseURL.asURL()
        let url = baseURL.appendingPathComponent(path)

        var request = URLRequest(url: url)
        request.method = method
        request.timeoutInterval = AppConstants.requestTimeout

        // Encode body based on the endpoint type
        switch self {
        case .login(let body):
            request = try JSONParameterEncoder.default.encode(body, into: request)

        case .refreshToken(let token):
            let body = RefreshTokenRequestDTO(refreshToken: token)
            request = try JSONParameterEncoder.default.encode(body, into: request)
        }

        return request
    }
}

// DTO specifically for the refresh token request body
private struct RefreshTokenRequestDTO: Encodable {
    let refreshToken: String

    enum CodingKeys: String, CodingKey {
        case refreshToken = "refresh_token"
    }
}
```

---

### `Cores/Data/Remote/TokenRefreshService.swift`

> **Explanation**: This service handles token refresh intelligently.
>
> **Problem being solved**: Imagine 3 concurrent API calls that all receive a 401 error.
> Without deduplication, all three would hit the refresh token endpoint in parallel —
> this is wasteful and can cause a race condition.
>
> **The solution**: If a refresh is already in progress, the next request "attaches"
> to the same publisher and waits for the result — rather than starting a new request.
>
> **If refresh fails**: All tokens are cleared and the user is redirected to Splash
> via NotificationCenter (`forceLogout`).

```swift
import Alamofire
import Combine
import Foundation

extension Notification.Name {
    /// Posted when refresh token fails — AppNavigator listens to this
    /// and moves the user back to the Splash screen
    static let forceLogout = Notification.Name("app.forceLogout")
}

final class TokenRefreshService {
    static let shared = TokenRefreshService()

    private var activePublisher: AnyPublisher<Void, APIError>?
    private let lock = NSLock()

    // A dedicated session WITHOUT an interceptor — to avoid an infinite loop
    // (if using the same session, a refresh token could trigger another 401,
    // then refresh again, and so on endlessly)
    private let rawSession = Session(configuration: .default)

    private init() {}

    func refresh() -> AnyPublisher<Void, APIError> {
        lock.lock()
        defer { lock.unlock() }

        // If a refresh is already in progress, return the same publisher
        if let existing = activePublisher {
            return existing
        }

        guard let refreshToken = SecureStorage.shared.refreshToken, !refreshToken.isEmpty else {
            return Fail(error: APIError.unauthorized).eraseToAnyPublisher()
        }

        let publisher = rawSession
            .request(APIRouter.refreshToken(refreshToken))
            .publishDecodable(type: BaseResponse<TokenDTO>.self)
            .value()
            .tryMap { response -> Void in
                guard response.isSuccess, let tokenData = response.data else {
                    throw APIError.unauthorized
                }
                // Save the new token
                SecureStorage.shared.accessToken = tokenData.accessToken
                if let newRefreshToken = tokenData.refreshToken {
                    SecureStorage.shared.refreshToken = newRefreshToken
                }
            }
            .mapError { error -> APIError in
                error as? APIError ?? APIError.networkError(error)
            }
            .handleEvents(
                receiveCompletion: { [weak self] _ in
                    // After completion (success/failure), clear the publisher
                    // so subsequent requests can start a new refresh if needed
                    self?.lock.lock()
                    self?.activePublisher = nil
                    self?.lock.unlock()
                }
            )
            .share()   // <-- Key to deduplication: all subscribers get the same result
            .eraseToAnyPublisher()

        activePublisher = publisher
        return publisher
    }
}
```

---

### `Cores/Data/Remote/APIClient.swift`

```swift
import Alamofire

final class APIClient {

    /// Main session with interceptor (inject token + handle 401)
    static let shared: Session = {
        let interceptor = APIInterceptor()
        return Session(interceptor: interceptor)
    }()

    /// Session without interceptor — ONLY for TokenRefreshService
    /// Do not use this for regular requests
    static let rawSession: Session = Session()
}
```

---

### `Cores/Data/Remote/APIInterceptor.swift`

> **Explanation**: The interceptor is the "middleman" between the app and the server.
>
> **`adapt`**: Called BEFORE every request — used to automatically inject
> the `Authorization: Bearer <token>` header.
>
> **`retry`**: Called WHEN a request FAILS with HTTP 401. The interceptor will:
>
> 1. Call `TokenRefreshService.shared.refresh()`
> 2. If successful → retry the failed request (automatically, with the new token)
> 3. If failed → clear all tokens, send a `forceLogout` notification, user goes to Splash

```swift
import Alamofire
import Combine
import Foundation

final class APIInterceptor: RequestInterceptor {
    private var cancellables = Set<AnyCancellable>()

    // MARK: - Inject Token
    func adapt(
        _ urlRequest: URLRequest,
        for session: Session,
        completion: @escaping (Result<URLRequest, Error>) -> Void
    ) {
        var request = urlRequest
        if let token = SecureStorage.shared.accessToken {
            request.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
        }
        completion(.success(request))
    }

    // MARK: - Handle HTTP 401
    func retry(
        _ request: Request,
        for session: Session,
        dueTo error: Error,
        completion: @escaping (RetryResult) -> Void
    ) {
        // Only handle HTTP 401, and only retry once
        guard
            let statusCode = request.response?.statusCode,
            statusCode == 401,
            request.retryCount == 0
        else {
            completion(.doNotRetry)
            return
        }

        AppLogger.debug("HTTP 401 detected — attempting token refresh")

        TokenRefreshService.shared.refresh()
            .receive(on: DispatchQueue.main)
            .sink(
                receiveCompletion: { result in
                    switch result {
                    case .finished:
                        break
                    case .failure(let error):
                        AppLogger.error("Token refresh failed: \(error.localizedDescription)")
                        SecureStorage.shared.clearAll()
                        NotificationCenter.default.post(name: .forceLogout, object: nil)
                        completion(.doNotRetry)
                    }
                },
                receiveValue: { _ in
                    AppLogger.debug("Token refresh success — retrying original request")
                    completion(.retry)
                }
            )
            .store(in: &cancellables)
    }
}
```

---

### `Cores/Base/BaseRepository.swift`

> **Explanation**: All Repositories simply extend `BaseRepository` and use
> `performRequest<T>(_:)` to call the API. The `BaseResponse` parser is already
> handled here — no need to rewrite it in every repository.
>
> **Parsing flow**:
>
> 1. Decode response into `BaseResponse<T>`
> 2. If `httpStatusCode == 401` → throw `.unauthorized` (interceptor handles retry/logout)
> 3. If `status == "00"` or `"01"` → return `data`
> 4. Otherwise → throw `.serverError` with the server's message

```swift
import Alamofire
import Combine

class BaseRepository {

    func performRequest<T: Decodable>(_ router: APIRouter) -> AnyPublisher<T, APIError> {
        APIClient.shared
            .request(router)
            .publishDecodable(type: BaseResponse<T>.self)
            .value()
            .tryMap { response -> T in
                // Body-level 401 — token expired from server response
                if response.isUnauthorized {
                    throw APIError.unauthorized
                }
                // Check success status
                guard response.isSuccess else {
                    throw APIError.serverError(message: response.errorMessage)
                }
                // Ensure data exists
                guard let data = response.data else {
                    throw APIError.serverError(message: response.errorMessage)
                }
                return data
            }
            .mapError { error -> APIError in
                if let apiError = error as? APIError { return apiError }
                // AFError from Alamofire (network error, timeout, etc.)
                return APIError.networkError(error)
            }
            .eraseToAnyPublisher()
    }
}
```

---

### `Cores/Base/BaseViewModel.swift`

> **Explanation**: All ViewModels extend `BaseViewModel`. Three important things:
>
> 1. **`isLoading`**: When set to `true`, `LoadingOverlay` automatically appears
>    covering the entire screen. When `false`, the overlay disappears.
>    No need to handle loading in every View — just in the ViewModel.
> 2. **`handleError`**: Handles all error types. If `.unauthorized`,
>    sends a forceLogout notification (AppNavigator handles the redirect to Splash).
>    For regular errors, saves to `errorMessage` to be displayed in the View.
> 3. **`cancellables`**: Where Combine subscriptions are stored to prevent leaks.

```swift
import Combine
import Foundation

class BaseViewModel: ObservableObject {

    @Published var errorMessage: String?

    var cancellables = Set<AnyCancellable>()

    /// Set to `true` to show the loading overlay, `false` to hide it
    var isLoading: Bool = false {
        didSet {
            DispatchQueue.main.async {
                if self.isLoading {
                    LoadingOverlay.shared.show()
                } else {
                    LoadingOverlay.shared.hide()
                }
            }
        }
    }

    /// Call in `receiveCompletion` to handle errors centrally
    func handleError(_ error: Error) {
        DispatchQueue.main.async { [weak self] in
            self?.isLoading = false

            if let apiError = error as? APIError, case .unauthorized = apiError {
                // Token is truly expired and refresh failed — force logout
                NotificationCenter.default.post(name: .forceLogout, object: nil)
            } else {
                self?.errorMessage = error.localizedDescription
            }
        }
    }
}
```

---

### `Commons/Components/LoadingOverlay.swift`

> **Explanation**: A loading indicator that covers the **entire screen** transparently
> so the user cannot tap anything while data is loading.
>
> It is implemented using a new UIKit `UIWindow` placed **on top of**
> the main application window — this is more robust than a regular SwiftUI overlay because
> it is unaffected by NavigationBar, TabBar, or the View hierarchy.
>
> **Usage**: No need to call manually from a View. `BaseViewModel.isLoading`
> is already connected automatically. If manual calls are needed:
> `LoadingOverlay.shared.show()` / `LoadingOverlay.shared.hide()`

```swift
import UIKit

final class LoadingOverlay {
    static let shared = LoadingOverlay()

    private var overlayWindow: UIWindow?

    private init() {}

    func show() {
        // Prevent duplicates — if already visible, ignore
        guard overlayWindow == nil else { return }

        DispatchQueue.main.async { [weak self] in
            guard let self = self else { return }

            // Get the active scene to create a window (iOS 13+)
            guard let windowScene = UIApplication.shared.connectedScenes
                .compactMap({ $0 as? UIWindowScene })
                .first(where: { $0.activationState == .foregroundActive })
            else { return }

            // Create a new window at the topmost level
            let overlay = UIWindow(windowScene: windowScene)
            overlay.windowLevel = UIWindow.Level.alert + 1  // above all windows
            overlay.backgroundColor = UIColor.black.withAlphaComponent(0.45)
            overlay.isUserInteractionEnabled = true         // block taps from passing through

            // UIActivityIndicatorView — .large style, white color for contrast
            let indicator = UIActivityIndicatorView(style: .large)
            indicator.color = .white
            indicator.translatesAutoresizingMaskIntoConstraints = false
            indicator.startAnimating()

            // Container to center the indicator exactly
            let container = UIViewController()
            container.view.backgroundColor = .clear
            container.view.addSubview(indicator)
            NSLayoutConstraint.activate([
                indicator.centerXAnchor.constraint(equalTo: container.view.centerXAnchor),
                indicator.centerYAnchor.constraint(equalTo: container.view.centerYAnchor)
            ])

            overlay.rootViewController = container
            overlay.makeKeyAndVisible()
            self.overlayWindow = overlay
        }
    }

    func hide() {
        DispatchQueue.main.async { [weak self] in
            self?.overlayWindow?.isHidden = true
            self?.overlayWindow = nil
        }
    }
}
```

---

### `Cores/Utils/SecureStorage.swift`

> **Explanation**: A wrapper for `SecureDefaults` (a library that encrypts data
> in UserDefaults using the Keychain). Use this to store tokens —
> **never store tokens in plain UserDefaults** as they are not encrypted.

```swift
import SecureDefaults

final class SecureStorage {
    static let shared = SecureStorage()

    private let defaults = SecureDefaults.shared

    private init() {}

    // MARK: - Tokens
    var accessToken: String? {
        get { defaults.string(forKey: "access_token") }
        set { defaults.set(newValue, forKey: "access_token") }
    }

    var refreshToken: String? {
        get { defaults.string(forKey: "refresh_token") }
        set { defaults.set(newValue, forKey: "refresh_token") }
    }

    // MARK: - User Info (optional, add as needed per project)
    var userId: String? {
        get { defaults.string(forKey: "user_id") }
        set { defaults.set(newValue, forKey: "user_id") }
    }

    // MARK: - Clear
    /// Call on logout — removes all sensitive data
    func clearAll() {
        defaults.removeObject(forKey: "access_token")
        defaults.removeObject(forKey: "refresh_token")
        defaults.removeObject(forKey: "user_id")
    }
}
```

---

### `Cores/Utils/Logger.swift`

```swift
import os.log
import Foundation

final class AppLogger {

    static func debug(
        _ message: String,
        file: String = #file,
        function: String = #function,
        line: Int = #line
    ) {
        #if DEBUG
        let filename = URL(fileURLWithPath: file).lastPathComponent
        os_log("[DEBUG] %{public}@ (%{public}@:%{public}d): %{public}@",
               filename, function, line, message)
        #endif
    }

    static func error(
        _ message: String,
        file: String = #file,
        function: String = #function,
        line: Int = #line
    ) {
        let filename = URL(fileURLWithPath: file).lastPathComponent
        os_log("[ERROR] %{public}@ (%{public}@:%{public}d): %{public}@",
               type: .error, filename, function, line, message)
    }

    static func info(_ message: String) {
        os_log("[INFO] %{public}@", type: .info, message)
    }
}
```

---

### `Cores/DI/Inject.swift`

> **Explanation**: `@Inject` is a property wrapper that makes it easy to retrieve
> a dependency from the Swinject container without having to write
> `AppAssembly.container.resolve(SomeType.self)!` every time.
>
> Usage in a ViewModel or other class:
>
> ```swift
> class SomeViewModel {
>     @Inject var loginUseCase: LoginUseCase
>     @Inject var secureStorage: SecureStorage
> }
> ```

```swift
import Swinject

@propertyWrapper
struct Inject<T> {
    lazy var wrappedValue: T = {
        guard let resolved = AppAssembly.container.resolve(T.self) else {
            fatalError(
                "[DI] Failed to resolve \(T.self). " +
                "Make sure it has been registered in the appropriate Assembly."
            )
        }
        return resolved
    }()

    init() {}
}
```

---

### `Cores/DI/AppAssembly.swift`

> **Explanation**: `AppAssembly` is the central registry for all dependencies.
> Each time a new module is added, add its Assembly to the `assemblies` array here.

```swift
import Swinject
import SwinjectAutoregistration

final class AppAssembly {

    // Global container accessible from @Inject
    static var container: Container = makeContainer()

    static func makeContainer() -> Container {
        let container = Container()

        // Register all assemblies here
        // Order matters: NetworkAssembly must be first as it is required by other assemblies
        let assemblies: [Assembly] = [
            NetworkAssembly(),
            SplashAssembly(),
            OnboardingAssembly(),
            LoginAssembly(),
            HomeAssembly()
        ]

        Assembler(assemblies, container: container)
        return container
    }
}
```

---

### `Cores/DI/NetworkAssembly.swift`

```swift
import Swinject

final class NetworkAssembly: Assembly {
    func assemble(container: Container) {
        // TokenRefreshService is a singleton and does not need to be registered in Swinject
        // Simply use TokenRefreshService.shared directly
    }
}
```

---

### `Cores/Navigation/AppNavigator.swift`

> **Explanation**: This navigator manages the main `UINavigationController`.
> All navigation goes through this navigator.
>
> **forceLogout listener**: When a `forceLogout` notification fires (token expired,
> refresh failed), the navigator immediately moves the user to the Splash screen and
> clears the entire navigation stack.

```swift
import UIKit
import SwiftUI
import Swinject

final class AppNavigator {
    private let container: Container
    let rootViewController: UINavigationController

    init(container: Container) {
        self.container = container

        // Start from the Splash screen
        let splashVM = container.resolve(SplashViewModel.self)!
        let splashView = SplashView(viewModel: splashVM, navigator: nil)
        let host = UIHostingController(rootView: AnyView(splashView))
        rootViewController = UINavigationController(rootViewController: host)
        rootViewController.setNavigationBarHidden(true, animated: false)

        // After rootViewController is ready, inject the navigator into SplashView
        // (done via a closure in each respective module)

        // Listen for forceLogout notifications from TokenRefreshService / BaseViewModel
        NotificationCenter.default.addObserver(
            self,
            selector: #selector(handleForceLogout),
            name: .forceLogout,
            object: nil
        )
    }

    deinit {
        NotificationCenter.default.removeObserver(self)
    }

    // MARK: - Navigation Actions

    /// Push to a new page (slide-in from the right animation)
    func push<V: View>(_ view: V) {
        let host = UIHostingController(rootView: view)
        rootViewController.pushViewController(host, animated: true)
    }

    /// Go back to the previous page
    func pop() {
        rootViewController.popViewController(animated: true)
    }

    /// Replace the root page (cannot go back — used after successful login or logout)
    func setRoot<V: View>(_ view: V) {
        let host = UIHostingController(rootView: view)
        rootViewController.setViewControllers([host], animated: true)
    }

    // MARK: - Force Logout Handler
    @objc private func handleForceLogout() {
        AppLogger.info("Force logout triggered — redirecting to Splash")
        SecureStorage.shared.clearAll()
        DispatchQueue.main.async { [weak self] in
            guard let self = self else { return }
            let splashVM = self.container.resolve(SplashViewModel.self)!
            let splashView = SplashView(viewModel: splashVM, navigator: self)
            self.setRoot(AnyView(splashView))
        }
    }
}
```

---

## Step 6 — Complete Module Example: Login

The Login module demonstrates the complete flow from Data → Domain → Presentation
with Swinject as the DI framework.

### Domain Layer

**`Cores/Domains/Entities/UserEntity.swift`**

```swift
// Entity is a pure Swift model — does not depend on Codable, Alamofire, etc.
struct UserEntity {
    let id: String
    let name: String
    let email: String
    let accessToken: String
    let refreshToken: String
}
```

**`Cores/Domains/UseCases/LoginUseCase.swift`**

```swift
import Combine

// Protocol defines the "contract" — what this use case can do
protocol LoginUseCase {
    func execute(email: String, password: String) -> AnyPublisher<UserEntity, APIError>
}

// Default implementation — this is what gets registered in Swinject
final class DefaultLoginUseCase: LoginUseCase {
    private let repository: AuthRepository

    init(repository: AuthRepository) {
        self.repository = repository
    }

    func execute(email: String, password: String) -> AnyPublisher<UserEntity, APIError> {
        repository.login(email: email, password: password)
    }
}
```

### Data Layer

**`Cores/Data/DTOs/Auth/LoginDTO.swift`**

```swift
struct LoginRequestDTO: Encodable {
    let email: String
    let password: String
}

struct LoginResponseDTO: Decodable {
    let id: String
    let name: String
    let email: String
    let accessToken: String
    let refreshToken: String

    func toEntity() -> UserEntity {
        UserEntity(
            id: id,
            name: name,
            email: email,
            accessToken: accessToken,
            refreshToken: refreshToken
        )
    }
}
```

**`Cores/Data/Repositories/AuthRepositoryImpl.swift`**

```swift
import Combine

// Protocol is defined in Domains/ so the Presentation layer can test without the Data layer
protocol AuthRepository {
    func login(email: String, password: String) -> AnyPublisher<UserEntity, APIError>
}

final class AuthRepositoryImpl: BaseRepository, AuthRepository {
    func login(email: String, password: String) -> AnyPublisher<UserEntity, APIError> {
        let requestDTO = LoginRequestDTO(email: email, password: password)
        return performRequest(APIRouter.login(requestDTO))
            .map { (dto: LoginResponseDTO) in dto.toEntity() }
            .eraseToAnyPublisher()
    }
}
```

### Presentation Layer

**`Presentation/Login/LoginViewModel.swift`**

```swift
import Combine

final class LoginViewModel: BaseViewModel {
    // Input from View
    @Published var email: String = ""
    @Published var password: String = ""

    // Output to View
    @Published var loginSuccess: Bool = false

    private let loginUseCase: LoginUseCase

    init(loginUseCase: LoginUseCase) {
        self.loginUseCase = loginUseCase
    }

    func login() {
        // Validate input
        guard !email.trimmingCharacters(in: .whitespaces).isEmpty else {
            errorMessage = L10n.Login.errorEmptyEmail
            return
        }
        guard !password.isEmpty else {
            errorMessage = L10n.Login.errorEmptyPassword
            return
        }

        isLoading = true  // LoadingOverlay automatically appears
        errorMessage = nil

        loginUseCase.execute(email: email, password: password)
            .receive(on: DispatchQueue.main)
            .sink(
                receiveCompletion: { [weak self] completion in
                    self?.isLoading = false  // LoadingOverlay automatically hides
                    if case .failure(let error) = completion {
                        self?.handleError(error)
                    }
                },
                receiveValue: { [weak self] user in
                    // Save token to secure storage
                    SecureStorage.shared.accessToken = user.accessToken
                    SecureStorage.shared.refreshToken = user.refreshToken
                    SecureStorage.shared.userId = user.id
                    self?.loginSuccess = true
                }
            )
            .store(in: &cancellables)
    }
}
```

**`Presentation/Login/LoginView.swift`**

```swift
import SwiftUI

struct LoginView: View {
    @ObservedObject var viewModel: LoginViewModel

    // Navigation callback — the navigator injects this closure from outside
    var onLoginSuccess: (() -> Void)?

    var body: some View {
        ScrollView {
            VStack(spacing: AppTheme.Spacing.lg) {

                // Logo / Header
                Text(L10n.Login.title)
                    .font(AppTheme.Font.bold(28))
                    .foregroundColor(AppTheme.Color.textPrimary.swiftUI)

                // Email Field
                VStack(alignment: .leading, spacing: AppTheme.Spacing.xs) {
                    TextField(L10n.Login.emailPlaceholder, text: $viewModel.email)
                        .keyboardType(.emailAddress)
                        .autocapitalization(.none)
                        .disableAutocorrection(true)
                        .padding(AppTheme.Spacing.md)
                        .background(Color(.systemGray6))
                        .cornerRadius(AppTheme.Radius.md)
                }

                // Password Field
                VStack(alignment: .leading, spacing: AppTheme.Spacing.xs) {
                    SecureField(L10n.Login.passwordPlaceholder, text: $viewModel.password)
                        .padding(AppTheme.Spacing.md)
                        .background(Color(.systemGray6))
                        .cornerRadius(AppTheme.Radius.md)
                }

                // Error Message
                if let error = viewModel.errorMessage {
                    Text(error)
                        .font(AppTheme.Font.regular(13))
                        .foregroundColor(AppTheme.Color.error.swiftUI)
                        .frame(maxWidth: .infinity, alignment: .leading)
                }

                // Login Button
                PrimaryButton(title: L10n.Login.button, action: viewModel.login)

            }
            .padding(AppTheme.Spacing.lg)
        }
        .navigationBarHidden(true)
        .onChange(of: viewModel.loginSuccess) { success in
            if success { onLoginSuccess?() }
        }
    }
}
```

### DI Registration

**`Cores/Modules/LoginAssembly.swift`**

```swift
import Swinject
import SwinjectAutoregistration

final class LoginAssembly: Assembly {
    func assemble(container: Container) {
        // Data layer
        // .unique = create a new instance each time it is resolved
        container.autoregister(AuthRepository.self, initializer: AuthRepositoryImpl.init)
            .inObjectScope(.unique)

        // Domain layer
        container.autoregister(LoginUseCase.self, initializer: DefaultLoginUseCase.init)
            .inObjectScope(.unique)

        // Presentation layer
        container.autoregister(LoginViewModel.self, initializer: LoginViewModel.init)
            .inObjectScope(.unique)
    }
}
```

---

## Step 7 — Module Stubs: Splash, Onboarding, Home

Generate complete stubs for these three modules following the exact same pattern as Login.

### Splash

- **Purpose**: First screen when the app opens. No user interaction.
- **ViewModel**: After a 2-second delay, navigate to Onboarding (if not seen before) or Login.
- **Logic**: Check `SecureStorage.shared.accessToken` — if present, go directly to Home. Check
  the `hasSeenOnboarding` flag in UserDefaults — if not set, go to Onboarding. Otherwise go to Login.
- **Assembly**: `SplashAssembly`

```swift
// Example SplashViewModel
final class SplashViewModel: BaseViewModel {
    var onNavigateToOnboarding: (() -> Void)?
    var onNavigateToLogin: (() -> Void)?
    var onNavigateToHome: (() -> Void)?

    func start() {
        DispatchQueue.main.asyncAfter(deadline: .now() + 2.0) { [weak self] in
            if SecureStorage.shared.accessToken != nil {
                self?.onNavigateToHome?()
            } else if UserDefaults.standard.bool(forKey: "hasSeenOnboarding") {
                self?.onNavigateToLogin?()
            } else {
                self?.onNavigateToOnboarding?()
            }
        }
    }
}
```

### Onboarding

- **Purpose**: App feature introduction, shown only once.
- **View**: `TabView` with 3 pages. The last page has a "Get Started" button.
- **ViewModel**: When "Get Started" is tapped, set `UserDefaults.standard.set(true, forKey: "hasSeenOnboarding")`
  then navigate to Login.
- **Assembly**: `OnboardingAssembly`

### Home

- **Purpose**: Main dashboard after successful login.
- **View**: Display a greeting with the user's name (`L10n.homeGreeting(name:)`).
- **ViewModel**: Fetch user profile data (example GET request use case).
- **Assembly**: `HomeAssembly`

---

## Step 8 — Common Components

Generate the following files in `Commons/Components/`:

### `PrimaryButton.swift`

```swift
import SwiftUI

struct PrimaryButton: View {
    let title: String
    let action: () -> Void
    var isEnabled: Bool = true

    var body: some View {
        Button(action: action) {
            Text(title)
                .font(AppTheme.Font.semiBold(16))
                .foregroundColor(.white)
                .frame(maxWidth: .infinity)
                .padding(AppTheme.Spacing.md)
                .background(
                    isEnabled
                        ? AppTheme.Color.primary.swiftUI
                        : AppTheme.Color.primary.swiftUI.opacity(0.5)
                )
                .cornerRadius(AppTheme.Radius.md)
        }
        .disabled(!isEnabled)
    }
}
```

### `ErrorView.swift`

```swift
import SwiftUI

struct ErrorView: View {
    let message: String
    var onRetry: (() -> Void)?

    var body: some View {
        VStack(spacing: AppTheme.Spacing.md) {
            Text(message)
                .font(AppTheme.Font.regular(14))
                .foregroundColor(AppTheme.Color.textSecondary.swiftUI)
                .multilineTextAlignment(.center)

            if let retry = onRetry {
                Button(L10n.buttonRetry, action: retry)
                    .font(AppTheme.Font.medium(14))
                    .foregroundColor(AppTheme.Color.primary.swiftUI)
            }
        }
        .padding(AppTheme.Spacing.lg)
    }
}
```

### `EmptyStateView.swift`

```swift
import SwiftUI

struct EmptyStateView: View {
    var title: String = L10n.emptyDefaultTitle
    var description: String = L10n.emptyDefaultDesc
    var actionTitle: String? = nil
    var onAction: (() -> Void)? = nil

    var body: some View {
        VStack(spacing: AppTheme.Spacing.md) {
            // Replace with a Lottie asset if available
            Image(systemName: "tray")
                .font(.system(size: 48))
                .foregroundColor(AppTheme.Color.textSecondary.swiftUI)

            Text(title)
                .font(AppTheme.Font.semiBold(16))
                .foregroundColor(AppTheme.Color.textPrimary.swiftUI)

            Text(description)
                .font(AppTheme.Font.regular(14))
                .foregroundColor(AppTheme.Color.textSecondary.swiftUI)
                .multilineTextAlignment(.center)

            if let actionTitle = actionTitle, let action = onAction {
                PrimaryButton(title: actionTitle, action: action)
                    .frame(maxWidth: 200)
            }
        }
        .padding(AppTheme.Spacing.xl)
        .frame(maxWidth: .infinity, maxHeight: .infinity)
    }
}
```

---

## Step 9 — Unit Test Structure

> **Explanation**: The test folder must be **identical** to the main project folder so
> developers can easily find the corresponding test file. Example: the test for
> `Presentation/Login/LoginViewModel.swift` lives at
> `PROJECT_NAMETests/Presentation/Login/LoginViewModelTests.swift`.

Generate the following test file as an example:

**`PROJECT_NAMETests/Presentation/Login/LoginViewModelTests.swift`**

```swift
import XCTest
import Combine
@testable import PROJECT_NAME

final class LoginViewModelTests: XCTestCase {
    private var sut: LoginViewModel!    // sut = System Under Test
    private var mockUseCase: MockLoginUseCase!
    private var cancellables = Set<AnyCancellable>()

    override func setUp() {
        super.setUp()
        mockUseCase = MockLoginUseCase()
        sut = LoginViewModel(loginUseCase: mockUseCase)
    }

    override func tearDown() {
        sut = nil
        mockUseCase = nil
        cancellables = []
        super.tearDown()
    }

    func test_login_withEmptyEmail_shouldSetErrorMessage() {
        sut.email = ""
        sut.password = "password123"

        sut.login()

        XCTAssertNotNil(sut.errorMessage)
        XCTAssertFalse(sut.loginSuccess)
    }

    func test_login_withValidCredentials_shouldSetLoginSuccess() {
        let expectation = expectation(description: "Login success")
        mockUseCase.mockResult = .success(UserEntity(
            id: "1", name: "Test", email: "test@test.com",
            accessToken: "token", refreshToken: "refresh"
        ))

        sut.email = "test@test.com"
        sut.password = "password123"
        sut.$loginSuccess
            .dropFirst()
            .sink { success in
                if success { expectation.fulfill() }
            }
            .store(in: &cancellables)

        sut.login()

        waitForExpectations(timeout: 1.0)
        XCTAssertTrue(sut.loginSuccess)
    }
}

// MARK: - Mock
final class MockLoginUseCase: LoginUseCase {
    var mockResult: Result<UserEntity, APIError> = .failure(.networkError(NSError()))

    func execute(email: String, password: String) -> AnyPublisher<UserEntity, APIError> {
        mockResult.publisher.eraseToAnyPublisher()
    }
}
```

---

## Step 10 — Xcode Setup Checklist

After all files are generated, confirm the following points with the user:

### Targets & Bundle IDs

- [ ] Three targets created: `PROJECT_NAME`, `PROJECT_NAME-Dev`, `PROJECT_NAME-UAT`
- [ ] Each target has its Bundle ID per the user's input
- [ ] Each target has its own `Info.plist`
- [ ] Orientation locked to Portrait in each target's `Info.plist`

### Build Settings

- [ ] **Target → Build Settings → Other Swift Flags**:
  - Production: `-D ENV_PRODUCTION`
  - Dev: `-D ENV_DEV`
  - UAT: `-D ENV_UAT`

### Firebase

- [ ] `GoogleService-Info.plist` is different for each target (Production/Dev/UAT
      each has their own Firebase project)
- [ ] Each `GoogleService-Info.plist` file is assigned to the correct target via
      **File Inspector → Target Membership**

### SPM

- [ ] All packages have been added and resolved
- [ ] Firebase products linked to each target: `FirebaseAnalytics`, `FirebaseCrashlytics`

### AppTheme

- [ ] `AppTheme.swift` — all `REPLACE_*` values replaced with the project's colors & fonts
- [ ] Font files (`.ttf`/`.otf`) copied to `Resources/Fonts/`
- [ ] Fonts registered in each target's `Info.plist` via the `UIAppFonts` key

### Assembly

- [ ] `AppAssembly.makeContainer()` includes all module Assemblies

---

## Notes for Claude — Mandatory Rules

**Strictly forbidden** (not compatible with iOS 13):

| Forbidden                                        | Replacement                                 |
| ------------------------------------------------ | ------------------------------------------- |
| `@StateObject`                                   | `@ObservedObject`                           |
| `NavigationStack`                                | `UINavigationController` via `AppNavigator` |
| `@main` + `App` protocol                         | `AppDelegate` + `@UIApplicationMain`        |
| `async/await`                                    | Combine (`AnyPublisher`)                    |
| `actor`                                          | Use `NSLock` / `DispatchQueue`              |
| `SwiftUI.ProgressView` for full-screen loading   | `LoadingOverlay.shared.show/hide()`         |

**Architecture rules**:

- ViewModels **must not** be instantiated inside a View (they must be injected from outside)
- Repository protocols live in `Cores/Domains/`, implementations live in `Cores/Data/Repositories/`
- DTOs (`Codable`) may only exist in `Cores/Data/DTOs/` — Entities (plain `struct`) go in `Cores/Domains/Entities/`
- Every feature module must have its own Assembly in `Cores/Modules/`
- All user-facing strings must go through `L10n.*` — no hardcoded strings allowed

---

## Appendix — Adding a New API Call

### Layer Architecture

```
ViewController / View → ViewModel → UseCase → Repository → Service → Backend API
```

### Create New vs Add to Existing?

| Situation | Decision |
|-----------|----------|
| New endpoint for an **existing** domain (e.g. a new Cart or Product endpoint) | **Add** to the existing Service, Repository, and UseCase |
| Endpoint for a **brand-new** domain with no existing representation | **Create new** Service, Repository, and UseCase files |

### Adding to an Existing Service & Repository (Steps A–F)

**A. Add endpoint constant** to the appropriate API enum file.

**B. Add Request/Response model** (new `struct` in the relevant Entity file).

**C. Update existing Service** — two places:
1. Add the new signature to the `protocol`.
2. Add the implementation in the `extension`.

**D. Update existing Repository** — same two places (protocol + extension). The repository only forwards the call to the service — no business logic here.

**E. Update existing UseCase** — add to protocol and implement in the Interactor class.

**F. Update existing ViewModel** — four places:
1. Add a new case to `UnauthorizedFlowEnum`.
2. Add the new API method in the `API Calls` extension.
3. Add the new case to `onContinueRequest()`.
4. Add the new case to `onUnauthorizedRequest()`.

### Creating New Files (Steps 1–6)

**1. API Enum** — Add endpoint constants in `Cores/Enum/<Domain>/`:
```swift
// Static endpoint
static let newFeature = "/service/api/mobile/new-feature"

// Dynamic endpoint (path parameter)
static let newFeatureDetail = { (id: Int) in "/service/api/mobile/new-feature/\(id)" }
```

**2. Entity Models** — Place in `Cores/Domains/Entities/<Domain>/`. All fields must be `optional` so decoding never fails on absent fields. All responses are wrapped in `BaseResponse<T>` — no custom wrappers needed.

**3. Service** — Place in `Cores/Data/Remotes/<Domain>/Services/`. Key rule for `getHeaders`:
- **GET**: `getHeaders(url: url)` — no body passed.
- **POST/PUT**: `getHeaders(body, url: url)` — body required for correct signature calculation.

**4. Repository** — Place in `Cores/Data/Repositories/<Domain>/`. Thin layer; only forwards calls to the service.

**5. UseCase (Interactor)** — Place in `Cores/Domains/UseCases/<Domain>/`. Always include `requestRefreshToken` from `TokenRepositoryProtocol` so the ViewModel can handle HTTP 401.

**6. ViewModel** — Receives the UseCase via `init`. Every authenticated endpoint needs three methods for the 401 flow: `requestRefreshToken()`, `onContinueRequest()`, and `onUnauthorizedRequest()`.

### HTTP 401 Token-Refresh Flow

```
API returns 401
  → append flow to unauthorizedFlows
  → call requestRefreshToken()
      ├── Refresh token missing → onUnauthorizedRequest() (show error)
      └── Token present → call refresh API
              ├── Success → save new tokens → onContinueRequest() (retry all flows)
              └── Failure → onUnauthorizedRequest() (show error / logout)
```

**Rules:**
- Always `append` to `unauthorizedFlows` **before** calling `requestRefreshToken()`.
- Call `removeAll` on a flow entry only **after** it succeeds (not on the 401 path).
- Never remove entries on the 401 path — `onContinueRequest()` still needs them.

### Response Status Checklist

```swift
if response.httpStatusCode == 401 {
    // Token expired — save flow and request refresh
    self.unauthorizedFlows.append(.<flowName>)
    self.requestRefreshToken()
} else if response.status == "00" || response.status == "01" {
    // Success — use response.data
} else if let message = response.message {
    self.error.onNext(message)
} else {
    self.error.onNext(ServiceError.pleaseCheckConnectionError)
}
```

| Status | Meaning |
|--------|---------|
| HTTP `401` | Token expired — trigger refresh |
| `"00"` / `"01"` | Success |
| `"02"` | Business error (check `message`) |
| `"ERR01"` | User blocked |
| `"OTP422-1"` | OTP limit exceeded |
| `"FORM400-xx"` | Form validation failed |

### New File Locations Summary

```
Cores/
├── Domains/
│   ├── Entities/<Domain>/NewFeature.swift         ← Request & Response models
│   └── UseCases/<Domain>/NewFeatureInteractor.swift ← UseCase protocol + implementation
├── Data/
│   ├── Remotes/<Domain>/Services/NewFeatureService.swift    ← HTTP requests (Alamofire)
│   └── Repositories/<Domain>/NewFeatureRepository.swift    ← Service ↔ UseCase bridge
└── Enum/<Domain>/<Domain>APIEnum.swift            ← Endpoint URL constants
```
