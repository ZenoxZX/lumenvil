# Lumenvil - System Overview

## Genel Mimari

3 bileşenden oluşan self-hosted Unity build otomasyon sistemi:

```
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────┐
│    Dashboard     │◄────►│     Backend      │◄────►│   Build Agent   │
│  (Next.js 14)   │      │  (.NET 6 API)    │      │ (.NET 6 Console)│
│    :3000         │      │  :5000 + SignalR  │      │  Unity + Steam  │
└─────────────────┘      └──────────────────┘      └─────────────────┘
     Any Device              SQLite DB              Windows/Mac/Linux
```

- **Dashboard** — Web arayüzü, herhangi bir cihazdan erişilebilir
- **Backend** — REST API + SignalR WebSocket hub, tüm iş mantığı ve veri yönetimi
- **Build Agent** — Unity Editor'ı çalıştıran, build işlemlerini gerçekleştiren servis

---

## 1. Backend (`src/Backend/`)

### Tech Stack

| Teknoloji | Kullanım |
|-----------|----------|
| .NET 6 Web API | REST endpoints |
| SignalR | Real-time WebSocket iletişimi |
| Entity Framework Core | ORM |
| SQLite | Veritabanı |
| BCrypt | Şifre hashing |
| JWT | Authentication |
| DotNetEnv | Environment variable yönetimi |

### Veri Modelleri (`Models/`)

#### User (`User.cs`)
- `Id` (Guid), `Username`, `Email`, `PasswordHash`
- `Role`: `Viewer(0)`, `Developer(1)`, `Admin(2)`
- `CreatedAt`, `LastLoginAt`
- Navigation: `TriggeredBuilds`

#### Project (`Project.cs`)
- `Id`, `Name`, `Description`
- `GitUrl`, `DefaultBranch`
- `UnityVersion`, `BuildPath`
- `SteamAppId`, `SteamDepotId`
- `IsActive`
- `NotificationSettingsJson` — Proje bazlı notification override (JSON)
- Navigation: `Builds`

#### Build (`Build.cs`)
- `Id`, `ProjectId`, `BuildNumber`
- `Branch`, `CommitHash`
- `ScriptingBackend`: `Mono` | `IL2CPP`
- `BuildTarget`: `StandaloneWindows64`
- `Status`: `Queued` → `Cloning` → `Building` → `Packaging` → `Uploading` → `Success` | `Failed` | `Cancelled`
- `StartedAt`, `CompletedAt`
- `OutputPath`, `BuildSize`
- `UploadToSteam`, `SteamBranch`, `SteamUploadStatus`, `SteamBuildId`
- `ErrorMessage`
- `TriggeredById`, `PipelineId`
- Navigation: `Project`, `TriggeredBy`, `Pipeline`, `Logs`

#### BuildLog (`BuildLog.cs`)
- `Id`, `BuildId`, `Timestamp`
- `Level`: `Info` | `Warning` | `Error`
- `Message`
- `Stage`: `Clone` | `Build` | `Package` | `Upload`

#### BuildTemplate (`BuildTemplate.cs`)
- `Id`, `Name`, `Description`
- `ProjectId` (null = global template)
- `Branch` (null = proje default'u)
- `ScriptingBackend`, `UploadToSteam`, `SteamBranch`
- `IsDefault` — Quick build için varsayılan template
- `CreatedById`

#### BuildPipeline (`BuildPipeline.cs`)
- `Id`, `Name`, `Description`
- `ProjectId` (null = global/reusable)
- `IsDefault`, `IsActive`
- `CreatedById`
- Navigation: `Processes`

#### BuildProcess (`BuildPipeline.cs`)
- `Id`, `PipelineId`, `Name`
- `Type`: `DefineSymbols(0)`, `PlayerSettings(1)`, `SceneList(2)`, `CustomCode(3)`, `ShellCommand(4)`, `FileCopy(5)`, `AssetSettings(6)`
- `Phase`: `PreBuild(0)` | `PostBuild(1)`
- `Order` — Pipeline zincirindeki sıra
- `ConfigurationJson` — Tipe özgü JSON konfigürasyon
- `IsEnabled`

**Process Konfigürasyon Tipleri:**

| Tip | Konfigürasyon | Açıklama |
|-----|---------------|----------|
| DefineSymbols | `{ add: [...], remove: [...] }` | Scripting define symbols ekle/çıkar |
| PlayerSettings | `{ companyName, productName, version, ... }` | Unity PlayerSettings değiştir |
| SceneList | `{ scenes: [...], mode: "include\|exclude" }` | Build'e dahil edilecek sahneler |
| CustomCode | `{ code: "...", usings: [...] }` | Özel C# kodu çalıştır |
| ShellCommand | `{ command, workingDirectory, timeoutSeconds }` | Shell/batch komutu çalıştır |
| FileCopy | `{ source, destination, pattern, recursive, overwrite }` | Dosya kopyala/taşı |

#### Setting (`Setting.cs`)
- Key-value store: `Key` (PK), `Value`
- Kullanım: `platform:steam`, `notifications`, `cleanup`

#### Platform Modelleri (`PlatformModels.cs`)
- `SteamConfig`: Username, Password, SteamCmdPath, DefaultBranch
- `BuildArtifact`: Upload için gerekli build bilgileri
- `UploadResult`: Upload sonucu

#### Notification Modelleri (`NotificationModels.cs`)
- `NotificationConfig`: Discord, Slack, Email, Webhook ayarları
- `ProjectNotificationConfig`: Proje bazlı override
- `BuildNotification`: Notification payload

#### Cleanup Modelleri (`CleanupSettings.cs`)
- `CleanupSettings`: MaxBuildsPerProject, MaxBuildAgeDays, MinFreeDiskSpaceGB, ScheduledHour, KeepSteamUploads
- `DiskSpaceInfo`: Drive bilgileri
- `CleanupResult`: Cleanup sonucu

### DTOs (`Models/DTOs/`)

| Dosya | İçerik |
|-------|--------|
| `AuthDTOs.cs` | LoginRequest, RegisterRequest, AuthResponse, UserResponse, CreateUserRequest, UpdateRoleRequest |
| `BuildDTOs.cs` | CreateBuildRequest, BuildResponse, BuildLogResponse, BuildDetailResponse |
| `ProjectDTOs.cs` | CreateProjectRequest, UpdateProjectRequest, ProjectResponse, ProjectNotification DTOs |
| `BuildTemplateDTOs.cs` | Create/Update/Response template DTOs |
| `PipelineDTOs.cs` | Pipeline CRUD DTOs, Process CRUD DTOs, ProcessTypeInfo |

### Controllers (`Controllers/`)

#### AuthController (`/api/auth`)
| Endpoint | Method | Auth | Açıklama |
|----------|--------|------|----------|
| `/login` | POST | - | Kullanıcı girişi, JWT token döner |
| `/register` | POST | Admin | Yeni kullanıcı oluştur |
| `/me` | GET | Any | Mevcut kullanıcı bilgisi |

#### BuildController (`/api/build`)
| Endpoint | Method | Auth | Açıklama |
|----------|--------|------|----------|
| `/` | GET | Any | Build listesi (sayfalı, proje filtreli) |
| `/{id}` | GET | Any | Build detay + loglar |
| `/` | POST | Admin, Developer | Yeni build başlat |
| `/{id}/cancel` | POST | Admin, Developer | Build iptal et |
| `/{id}/logs` | GET | Any | Build logları (incremental) |
| `/{id}/upload` | POST | Admin, Developer | Steam'e manual upload tetikle |

#### ProjectController (`/api/project`)
| Endpoint | Method | Auth | Açıklama |
|----------|--------|------|----------|
| `/` | GET | Any | Tüm projeler (build istatistikleriyle) |
| `/{id}` | GET | Any | Proje detay |
| `/` | POST | Admin, Developer | Yeni proje |
| `/{id}` | PUT | Admin, Developer | Proje güncelle |
| `/{id}` | DELETE | Admin | Proje sil |

#### GitController (`/api/git`)
| Endpoint | Method | Auth | Açıklama |
|----------|--------|------|----------|
| `/branches` | GET | Any | Git repo branch listesi (`git ls-remote`) |
| `/validate` | GET | Any | Git repo doğrulama |

#### UserController (`/api/user`)
| Endpoint | Method | Auth | Açıklama |
|----------|--------|------|----------|
| `/` | GET | Admin | Tüm kullanıcılar |
| `/{id}` | GET | Admin | Kullanıcı detay |
| `/` | POST | Admin | Yeni kullanıcı |
| `/{id}/role` | PUT | Admin | Rol güncelle (kendini demote edemez) |
| `/{id}` | DELETE | Admin | Kullanıcı sil (kendini silemez) |

#### BuildTemplateController (`/api/buildtemplate`)
| Endpoint | Method | Auth | Açıklama |
|----------|--------|------|----------|
| `/` | GET | Any | Template listesi (proje filtreli + global) |
| `/{id}` | GET | Any | Template detay |
| `/` | POST | Admin, Developer | Yeni template |
| `/{id}` | PUT | Admin, Developer | Template güncelle |
| `/{id}` | DELETE | Admin, Developer | Template sil |

#### PipelineController (`/api/pipeline`)
| Endpoint | Method | Auth | Açıklama |
|----------|--------|------|----------|
| `/` | GET | Any | Pipeline listesi |
| `/{id}` | GET | Any | Pipeline detay (process'lerle) |
| `/` | POST | Admin, Developer | Yeni pipeline |
| `/{id}` | PUT | Admin, Developer | Pipeline güncelle |
| `/{id}` | DELETE | Admin, Developer | Pipeline sil |
| `/{pipelineId}/process` | POST | Admin, Developer | Process ekle |
| `/{pipelineId}/process/{processId}` | PUT | Admin, Developer | Process güncelle |
| `/{pipelineId}/process/{processId}` | DELETE | Admin, Developer | Process sil |
| `/{pipelineId}/reorder` | PUT | Admin, Developer | Process sıralaması değiştir |
| `/{id}/scripts` | GET | Anonymous | Unity script'leri generate et |
| `/types` | GET | Any | Kullanılabilir process tipleri |

#### SettingsController (`/api/settings`)
| Endpoint | Method | Auth | Açıklama |
|----------|--------|------|----------|
| `/steam` | GET | Admin | Steam ayarları (şifre maskelenmiş) |
| `/steam` | PUT | Admin | Steam ayarları güncelle |
| `/steam/test` | POST | Admin | Steam bağlantı testi |
| `/platforms` | GET | Admin | Desteklenen platformlar |
| `/notifications` | GET | Admin | Notification ayarları |
| `/notifications` | PUT | Admin | Notification ayarları güncelle |
| `/notifications/test/{channel}` | POST | Admin | Test notification gönder |
| `/cleanup` | GET | Admin | Cleanup ayarları |
| `/cleanup` | PUT | Admin | Cleanup ayarları güncelle |
| `/cleanup/run` | POST | Admin | Manual cleanup çalıştır |
| `/disk` | GET | Admin | Disk alan bilgisi |

#### HealthController (`/api/health`)
| Endpoint | Method | Auth | Açıklama |
|----------|--------|------|----------|
| `/` | GET | - | Sağlık kontrolü |

### Services (`Services/`)

#### BuildQueueService
- `BackgroundService` olarak çalışır
- `Channel<Guid>` ile unbounded build kuyruğu
- Build oluşturulunca → kuyruk → SignalR ile `BuildQueued` event'i agent'a gönderilir
- Status güncellemelerini veritabanı + SignalR ile yayınlar
- Her status değişikliğinde ilgili notification'ı tetikler

#### AuthService
- `BCrypt.Net` ile şifre hashing
- JWT token üretimi (7 gün süreli)
- Claims: NameIdentifier, Name, Email, Role

#### GitApiService
- `git ls-remote --heads` ile branch listesi
- 30 saniye timeout
- Authentication/NotFound exception handling

#### SettingsService
- SQLite `Settings` tablosunda key-value store
- Steam config, notification config gibi JSON serialized ayarlar
- `IServiceScopeFactory` ile scoped DbContext kullanımı

#### CodeGeneratorService
- Pipeline process'lerinden Unity C# Editor script'leri üretir
- PreBuild: `IPreprocessBuildWithReport` implementasyonu
- PostBuild: `IPostprocessBuildWithReport` implementasyonu
- Her process tipi için spesifik C# kodu generate eder
- Script'ler `Assets/Editor/` altına inject edilir, build sonrası temizlenir

#### BuildCleanupService
- `BackgroundService`, saatte bir kontrol
- Zamanlanmış cleanup (configurable saat)
- Acil disk alanı cleanup (minimum GB eşiği)
- Proje başına max build sayısı, max build yaşı
- Steam upload'ları koruma opsiyonu
- Build dosyalarını siler, DB kaydını günceller

#### Notification Services (`Services/Notifications/`)

| Servis | Açıklama |
|--------|----------|
| `NotificationService` | Orchestrator — config yönetimi, proje bazlı override, paralel gönderim |
| `DiscordNotifier` | Discord webhook — rich embed formatı (renk kodlu, field'lı) |
| `SlackNotifier` | Slack webhook — Block Kit formatı (header, section, context) |
| `WebhookNotifier` | Generic webhook — JSON payload + HMAC-SHA256 imza |

**Notification Events:** BuildStarted, BuildCompleted, BuildFailed, BuildCancelled, UploadCompleted, UploadFailed

#### Platform Services (`Services/Platforms/`)

| Servis | Açıklama |
|--------|----------|
| `IPlatformUploader` | Platform uploader interface |
| `PlatformUploaderFactory` | Platform bazlı uploader factory (şu an sadece Steam) |
| `SteamUploader` | SteamCMD ile upload, VDF generate, cross-platform path detection |
| `SteamVdfGenerator` | `app_build.vdf` ve `depot_build.vdf` dosya üretimi |

### SignalR Hub (`Hubs/BuildHub.cs`)

**Client → Server Methods:**
| Method | Parametreler | Açıklama |
|--------|-------------|----------|
| `JoinBuildGroup` | buildId | Build grubuna katıl (real-time log takibi) |
| `LeaveBuildGroup` | buildId | Build grubundan ayrıl |
| `RegisterAgent` | agentName | Build agent kaydı |
| `UpdateBuildStatus` | buildId, status, errorMessage? | Build durumu güncelle |
| `AddBuildLog` | buildId, level, message, stage | Build logu ekle |
| `SendBuildProgress` | buildId, stage, progress, message | İlerleme bilgisi gönder |
| `BuildCompleted` | buildId, success, outputPath?, buildSize? | Build tamamlandı |
| `UpdateBuildCommitHash` | buildId, commitHash? | Commit hash güncelle |

**Server → Client Events:**
| Event | Açıklama |
|-------|----------|
| `BuildQueued` | Yeni build kuyruğa alındı (agent bu sinyali dinler) |
| `BuildStatusUpdated` | Build durumu değişti |
| `BuildLogAdded` | Yeni log eklendi |
| `BuildProgress` | İlerleme güncellendi |
| `BuildCompleted` | Build tamamlandı |
| `BuildCommitHashUpdated` | Commit hash güncellendi |
| `AgentConnected` | Agent bağlandı |

### Konfigürasyon

**`appsettings.json`:**
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=../../database/buildautomation.db"
  },
  "Jwt": {
    "Key": "BuildAutomationSecretKey...",
    "Issuer": "BuildAutomation",
    "Audience": "BuildAutomation"
  }
}
```

**Environment Variables (.env):**
```
JWT_KEY, JWT_ISSUER, JWT_AUDIENCE
ADMIN_USERNAME, ADMIN_PASSWORD, ADMIN_EMAIL
DATABASE_PATH
```

**CORS:** `http://localhost:3000`, `http://127.0.0.1:3000`

---

## 2. Build Agent (`src/BuildAgent/`)

### Tech Stack

| Teknoloji | Kullanım |
|-----------|----------|
| .NET 6 Console App | Cross-platform çalıştırılabilir |
| SignalR Client | Backend ile real-time iletişim |
| Microsoft.Extensions.Hosting | BackgroundService altyapısı |

### Konfigürasyon (`appsettings.json`)
```json
{
  "HubUrl": "http://localhost:5000/hubs/build",
  "AgentName": "build-agent-01",
  "UnityHubPath": "C:\\Program Files\\Unity\\Hub\\Editor",
  "BuildOutputBase": "./builds",
  "WorkspacePath": "./workspace"
}
```

### Services

#### BuildService (`Services/BuildService.cs`)
- `BackgroundService` olarak çalışır
- SignalR hub'a bağlanır → `OnBuildQueued` event'ini dinler
- `ConcurrentQueue<BuildJob>` + `SemaphoreSlim(1)` ile build kuyruğu
- Varsayılan: 1 concurrent build

#### AgentHubClient (`Services/AgentHubClient.cs`)
- SignalR `HubConnection` wrapper
- Auto-reconnect: 0s, 2s, 5s, 10s aralıklarla
- Reconnect sonrası otomatik agent re-registration
- Event: `OnBuildQueued`
- Methods: `UpdateBuildStatusAsync`, `AddBuildLogAsync`, `SendBuildProgressAsync`, `BuildCompletedAsync`, `UpdateBuildCommitHashAsync`

#### BackendApiClient (`Services/BackendApiClient.cs`)
- HTTP client ile Backend API'ye istek
- Pipeline scripts endpoint'ini çağırır: `GET /api/pipeline/{id}/scripts`

#### UnityBuildRunner (`Services/UnityBuildRunner.cs`)

**Build Akışı:**
1. **Git İşlemleri** (GitUrl varsa)
   - Repo varsa → fetch + checkout + pull + clean (Library/ korumalı)
   - Repo yoksa → clone (single-branch)
   - Commit hash'i raporla
2. **Pipeline Script Injection** (PipelineId varsa)
   - Backend API'den script'leri çek
   - `Assets/Editor/LumenvilPreBuildProcessor.cs` yazılır
   - `Assets/Editor/LumenvilPostBuildProcessor.cs` yazılır
3. **Unity Build**
   - Unity Editor'ı bul (version bazlı, Unity Hub path altında)
   - Batchmode parametreleri: `-quit -batchmode -nographics -projectPath -buildTarget -executeMethod BuildScript.BuildWindows -outputPath -scriptingBackend -logFile`
   - Log dosyası real-time monitor edilir (500ms interval)
   - Progress regex ile ilerleme parse edilir
   - Cancellation token desteği
4. **Tamamlanma**
   - Başarılı: build size hesapla, `BuildCompleted(success=true)` gönder
   - Başarısız: son 5 error satırını raporla
5. **Cleanup** (finally)
   - Inject edilen pipeline script'leri sil (.cs + .meta)

**Unity Editor Path Detection:**
- macOS: `/Applications/Unity/Hub/Editor/{version}/Unity.app/Contents/MacOS/Unity`
- Linux: `~/Unity/Hub/Editor/{version}/Editor/Unity`
- Windows: `C:\Program Files\Unity\Hub\Editor\{version}\Editor\Unity.exe`

#### GitService (`Services/GitService.cs`)
- Clone: `git clone --branch {branch} --single-branch "{url}" "{name}"`
- Update: `git fetch --all` → `git checkout {branch}` → `git pull` → `git clean -fdx -e Library/`
- Library/ klasörü temizlenmez (cache korunur)
- Commit hash: `git rev-parse HEAD`
- 5 dakika timeout
- Progress bilgisi SignalR ile gönderilir

### Model (`Models/BuildJob.cs`)
```csharp
BuildJob {
    BuildId, ProjectId, ProjectName, BuildNumber,
    Branch, ScriptingBackend, UnityVersion,
    BuildPath, GitUrl, PipelineId
}

PipelineScripts {
    PipelineId, PipelineName, HasScripts,
    PreBuildScript, PostBuildScript
}
```

---

## 3. Dashboard (`src/Dashboard/`)

### Tech Stack

| Teknoloji | Kullanım |
|-----------|----------|
| Next.js 14 | React framework (App Router) |
| TypeScript 5 | Tip güvenliği |
| Tailwind CSS | Styling |
| shadcn/ui | UI component library |
| @microsoft/signalr | Real-time iletişim |
| lucide-react | İkonlar |

### Sayfa Yapısı (`app/`)

```
app/
├── layout.tsx          # Root layout (dark theme, Inter font, Toaster)
├── page.tsx            # Root redirect (auth check → /dashboard veya /login)
├── globals.css         # Tailwind + tema değişkenleri
├── login/
│   └── page.tsx        # Login sayfası
└── dashboard/
    ├── layout.tsx      # Dashboard layout (sidebar, nav, auth guard, SignalR connect)
    ├── page.tsx        # Overview (stats, running builds, quick build, recent builds)
    ├── builds/
    │   ├── page.tsx    # Build listesi + new build form
    │   └── [id]/
    │       └── page.tsx # Build detay (progress bar, info, Steam, live logs)
    ├── projects/
    │   ├── page.tsx    # Proje listesi + create modal
    │   └── [id]/
    │       └── edit/
    │           └── page.tsx # Proje düzenleme
    ├── templates/
    │   └── page.tsx    # Template yönetimi
    ├── pipelines/
    │   ├── page.tsx    # Pipeline listesi + create modal
    │   └── [id]/
    │       └── page.tsx # Pipeline detay (process chain, script preview)
    ├── users/
    │   └── page.tsx    # Admin: kullanıcı yönetimi
    └── settings/
        └── page.tsx    # Admin: Steam, Notifications, Cleanup, Disk space
```

### Sidebar Navigasyonu

| Sayfa | İkon | Erişim |
|-------|------|--------|
| Dashboard | LayoutDashboard | Herkes |
| Builds | Hammer | Herkes |
| Projects | FolderKanban | Herkes |
| Templates | FileCode | Herkes |
| Pipelines | Workflow | Herkes |
| Users | Users | Admin only |
| Settings | Settings | Admin only |

### Lib (`lib/`)

#### `api.ts`
- `API_BASE`: `NEXT_PUBLIC_API_URL` veya `http://localhost:5000/api`
- `fetchApi<T>()`: Generic fetch wrapper
  - Otomatik JWT Bearer header
  - 401 → localStorage temizle + login'e redirect
  - Hata mesajı parse
- **40+ API fonksiyonu**: Auth, Projects, Builds, Git, Users, Settings (Steam, Notifications, Cleanup), Templates, Pipelines, Processes

#### `auth.ts`
- `localStorage` tabanlı token/user saklama
- `hasRole()`: Role hierarchy kontrolü (`Admin(2) > Developer(1) > Viewer(0)`)
- Backend role'ü number olarak gönderir, frontend hem number hem string destekler

#### `signalr.ts`
- `HUB_URL`: `NEXT_PUBLIC_HUB_URL` veya `http://localhost:5000/hubs/build`
- Singleton `HubConnection` yönetimi
- Auto-reconnect
- Event callback pattern (subscribe/unsubscribe)
- Events: `BuildProgress`, `BuildStatusUpdated`, `BuildLogAdded`, `BuildCompleted`
- Group methods: `joinBuildGroup`, `leaveBuildGroup`

#### `useSignalR.ts`
- React hooks: `useBuildProgress`, `useBuildStatusUpdated`, `useBuildLogAdded`, `useBuildCompleted`, `useBuildGroup`
- `useRef` ile stale closure önleme

#### `utils.ts`
- `cn()`: Tailwind class merge (clsx + twMerge)
- `formatDate()`, `formatDuration()`, `formatSize()`

### Types (`types/index.ts`)

Tüm TypeScript interface'leri:
- `User`, `AuthResponse`
- `Project`, `ProjectNotificationSettings`
- `Build`, `BuildLog`, `BuildDetail`
- `BuildTemplate`, `CleanupSettings`, `DiskSpaceInfo`
- `BuildPipeline`, `BuildPipelineDetail`, `BuildProcess`
- `PaginatedResponse<T>`
- Request/Response type'ları
- Enum-like union type'lar: `BuildStatus`, `ScriptingBackend`, `LogLevel`, `BuildStage`, `ProcessType`, `BuildPhase`, `NotificationEvent`

### Components (`components/`)

| Component | Açıklama |
|-----------|----------|
| `BuildProgress.tsx` | Build progress card + live log viewer (SignalR) |
| `BuildProgressBar.tsx` | Stage-based visual progress bar (Queued→Cloning→Building→Packaging→Uploading→Complete) |
| `BuildLogViewer.tsx` | Log viewer (search, level/stage filter, auto-scroll, color-coded) |
| `BuildList.tsx` | Paginated build listesi (status badge, link to detail) |
| `NewBuildForm.tsx` | Build oluşturma formu (proje, branch, backend, steam, pipeline seçimi) |
| `BuildNotifications.tsx` | Toast notification'lar (build status değişikliklerinde) |
| `ui/*` | shadcn/ui primitives (button, card, input, select, dialog, badge, toast, table, alert-dialog, checkbox, switch, textarea, progress, label) |

---

## 4. Unity Build Script (`scripts/UnityBuildScript.cs`)

Unity projesinin `Assets/Editor/BuildScript.cs` dosyasına konulması gereken script:

- `BuildScript.BuildWindows()` — Build Agent tarafından `-executeMethod` ile çağrılır
- Komut satırı argümanları: `-outputPath`, `-scriptingBackend`
- IL2CPP: Release compiler configuration
- Mono: Mono2x scripting implementation
- Build sonucu raporlama (size, time, errors)
- Hata durumunda `EditorApplication.Exit(1)`

---

## 5. Başlatma (`start.sh`)

```bash
./start.sh
```

Sırasıyla başlatır:
1. **Backend** (`dotnet run`) — Port 5000
2. Backend hazır olana kadar bekler (health check: `/api/health`)
3. **Build Agent** (`dotnet run`) — Backend'e SignalR ile bağlanır
4. **Dashboard** (`npm run dev`) — Port 3000

`Ctrl+C` ile tüm servisleri durdurur (cleanup trap).

---

## 6. Veritabanı

**SQLite**: `database/buildautomation.db`

**Tablolar:**
| Tablo | İlişki |
|-------|--------|
| Users | — |
| Projects | → Builds (1:N) |
| Builds | → Project (N:1), → User (N:1), → Pipeline (N:1), → BuildLogs (1:N) |
| BuildLogs | → Build (N:1) |
| BuildTemplates | → Project (N:1), → User (N:1) |
| BuildPipelines | → Project (N:1), → User (N:1), → BuildProcesses (1:N) |
| BuildProcesses | → Pipeline (N:1) |
| Settings | Key-value store |

**Indexes:**
- User: Username (unique), Email (unique)
- Project: Name (unique)
- Build: ProjectId + BuildNumber (unique composite)
- BuildLog: BuildId
- BuildTemplate: Name
- BuildPipeline: Name
- BuildProcess: PipelineId + Order

---

## 7. Yetkilendirme Matrisi

| Özellik | Viewer | Developer | Admin |
|---------|--------|-----------|-------|
| Dashboard görüntüleme | ✅ | ✅ | ✅ |
| Build listesi/detay | ✅ | ✅ | ✅ |
| Proje listesi/detay | ✅ | ✅ | ✅ |
| Template/Pipeline görüntüleme | ✅ | ✅ | ✅ |
| Build başlatma/iptal | ❌ | ✅ | ✅ |
| Proje oluşturma/düzenleme | ❌ | ✅ | ✅ |
| Template oluşturma/düzenleme | ❌ | ✅ | ✅ |
| Pipeline oluşturma/düzenleme | ❌ | ✅ | ✅ |
| Steam'e upload | ❌ | ✅ | ✅ |
| Kullanıcı yönetimi | ❌ | ❌ | ✅ |
| Sistem ayarları | ❌ | ❌ | ✅ |
| Proje silme | ❌ | ❌ | ✅ |

---

## 8. İletişim Akışları

### Build Başlatma Akışı
```
Dashboard                    Backend                     Build Agent
    │                           │                            │
    │── POST /api/build ──────►│                            │
    │                           │── DB: Build oluştur        │
    │                           │── Queue: BuildId ekle      │
    │                           │── SignalR: BuildQueued ────►│
    │                           │                            │── Git clone/fetch
    │◄── SignalR: StatusUpdate ─│◄── SignalR: Status=Cloning │
    │                           │                            │── Pipeline inject
    │                           │                            │── Unity build start
    │◄── SignalR: StatusUpdate ─│◄── SignalR: Status=Building│
    │◄── SignalR: BuildProgress │◄── SignalR: Progress ──────│
    │◄── SignalR: BuildLogAdded │◄── SignalR: AddBuildLog ───│
    │                           │                            │── Build complete
    │◄── SignalR: BuildCompleted│◄── SignalR: BuildCompleted │
    │                           │── Notification gönder       │
    │                           │── Pipeline cleanup ─────────│
```

### Notification Akışı
```
BuildQueueService
    │── Status değişikliği
    │── NotificationEvent belirleme
    │── NotificationService.SendNotificationAsync()
         │── Proje bazlı override kontrol
         │── Global config kontrol
         │── Paralel gönderim:
              ├── DiscordNotifier (webhook + embed)
              ├── SlackNotifier (webhook + Block Kit)
              └── WebhookNotifier (JSON + HMAC)
```

---

## 9. Roadmap

- [ ] Paralel build + Library klasörü caching
- [ ] Email notifications (SMTP)
- [ ] Build analytics & istatistik
- [ ] Windows Service installer
- [ ] Docker deployment
- [ ] macOS/Linux build desteği
