# Lumenvil - Detaylı Analiz Raporu

> **Tarih:** 2026-03-09
> **Hedef Platform:** Windows (ana öncelik)
> **Durum:** Test öncesi analiz tamamlandı

---

## İçindekiler

1. [Kritik Güvenlik Açıkları](#1-kritik-güvenlik-açıkları)
2. [Kritik Doğruluk Hataları (Correctness)](#2-kritik-doğruluk-hataları)
3. [Race Condition ve Eşzamanlılık Sorunları](#3-race-condition-ve-eşzamanlılık-sorunları)
4. [Performans Sorunları](#4-performans-sorunları)
5. [Veritabanı Sorunları](#5-veritabanı-sorunları)
6. [API Tasarım Sorunları](#6-api-tasarım-sorunları)
7. [Eksik Middleware ve Altyapı](#7-eksik-middleware-ve-altyapı)
8. [Kod Organizasyonu ve Kalite](#8-kod-organizasyonu-ve-kalite)
9. [Dashboard (Frontend) Sorunları](#9-dashboard-frontend-sorunları)
10. [Build Agent Sorunları](#10-build-agent-sorunları)
11. [Eklenebilecek Özellikler](#11-eklenebilecek-özellikler)
12. [Windows Uyumluluk Notları](#12-windows-uyumluluk-notları)
13. [Test Planı](#13-test-planı)

---

## 1. Kritik Güvenlik Açıkları

### 1.1 JWT Secret Key Sorunu
- **Dosya:** `src/Backend/appsettings.json:13`, `src/Backend/Services/AuthService.cs:77`
- **Sorun:** JWT key appsettings.json'da plaintext olarak mevcut: `"BuildAutomationSecretKey123456789012345678901234567890"`
- **Ek Sorun:** `AuthService.cs:77` token **üretirken** `_configuration["Jwt:Key"]` okuyor (appsettings'den). Ancak `Program.cs:34` token **doğrularken** `JWT_KEY` environment variable'ını kullanıyor. Eğer env var set edilmişse ama appsettings farklıysa, üretilen token'lar doğrulanamaz.
- **Etki:** Token forgery, authentication bypass
- **Çözüm:** Her iki yerde de aynı kaynaktan (env var > appsettings fallback) okunmalı. Hardcoded default kaldırılmalı.

### 1.2 Steam Şifresi Güvensiz Saklanıyor
- **Dosya:** `src/Backend/Services/Platforms/Steam/SteamUploader.cs:119,152`
- **Dosya:** `src/Backend/Models/PlatformModels.cs:29`
- **Sorun:** Steam password CLI argümanı olarak geçiriliyor (Windows'ta `tasklist` veya Process Explorer ile görünür). Ayrıca DB'de plaintext JSON olarak saklanıyor.
- **Çözüm:** DPAPI (Windows) veya AES encryption ile şifreleme. CLI argümanları yerine stdin pipe veya config dosyası kullanılmalı.

### 1.3 SignalR Hub'da Authentication Yok
- **Dosya:** `src/Backend/Hubs/BuildHub.cs`
- **Sorun:** Hub class'ında `[Authorize]` attribute'ü yok. Herhangi bir anonim WebSocket bağlantısı:
  - `RegisterAgent` çağırarak sahte agent olabilir
  - `UpdateBuildStatus`, `AddBuildLog`, `BuildCompleted` çağırarak DB'ye yazabilir
  - Build durumunu değiştirebilir, sahte log inject edebilir
- **Çözüm:** Hub'a `[Authorize]` eklemek. Agent'lar için ayrı API key veya JWT mekanizması.

### 1.4 Pipeline Script Endpoint'i Açık
- **Dosya:** `src/Backend/Controllers/PipelineController.cs:376`
- **Sorun:** `[AllowAnonymous]` ile işaretli. Auth olmadan herhangi bir pipeline'ın C# script'leri okunabilir. Script'ler hassas config değerleri (define symbols, file paths, player settings) içerebilir.
- **Çözüm:** `[AllowAnonymous]` kaldırılmalı. Agent için ayrı auth mekanizması gerekli.

### 1.5 Code Injection (Kod Enjeksiyonu)
- **Dosya:** `src/Backend/Services/CodeGeneratorService.cs:218-228`
- **Sorun:** Pipeline config'den gelen user string'leri (CompanyName, ProductName, Version, define symbols) C# string literal'lerine escape edilmeden gömülüyor.
- **Örnek:** `ProductName` = `foo"; System.IO.File.Delete("important");` → derlenir ve çalışır
- **Çözüm:** Tüm string değerler C# string escape'i ile sanitize edilmeli (`"` → `\"`, `\` → `\\` vb.)

### 1.6 Git URL Command Injection
- **Dosya:** `src/Backend/Services/GitApiService.cs:38`
- **Sorun:** User-supplied `gitUrl` sadece `IsNullOrWhiteSpace` kontrolü ile doğrulanıyor, sonra doğrudan `ProcessStartInfo.Arguments` string'ine gömülüyor.
- **Çözüm:** URL format validation + `ProcessStartInfo.ArgumentList` kullanımı (string concatenation yerine).

### 1.7 Default Admin Password
- **Dosya:** `src/Backend/Program.cs:138`
- **Sorun:** Env variable yoksa `admin123` şifresi kullanılıyor.
- **Çözüm:** İlk kurulumda zorunlu şifre değiştirme mekanizması.

---

## 2. Kritik Doğruluk Hataları

### 2.1 BuildCompleted: OutputPath ve BuildSize DB'ye Kaydedilmiyor
- **Dosya:** `src/Backend/Hubs/BuildHub.cs:78-89`
- **Sorun:** Agent `BuildCompleted` çağırdığında `outputPath` ve `buildSize` parametreleri alınıyor ama sadece SignalR broadcast ediliyor — DB'ye **yazılmıyor**.
- **Etki:** `Build.OutputPath` ve `Build.BuildSize` her zaman `null` kalır. `BuildController.TriggerUpload` (satır 238) `build.OutputPath` kontrol ediyor ve her zaman başarısız olur → **Steam upload asla çalışmaz**.
- **Çözüm:** `UpdateBuildStatusAsync` metodu veya yeni bir metot ile bu değerler DB'ye kaydedilmeli.

### 2.2 Build Cancel Agent'a Sinyal Göndermiyor
- **Dosya:** `src/Backend/Controllers/BuildController.cs:177-194`
- **Sorun:** Cancel sadece DB'deki status'u `Cancelled` yapıyor. Agent'a SignalR üzerinden hiçbir sinyal gönderilmiyor. Agent build'e devam eder ve `BuildCompleted` ile status'u `Success` veya `Failed` olarak **üzerine yazar**.
- **Etki:** Build cancel hiçbir zaman gerçekten çalışmaz.
- **Çözüm:**
  1. SignalR hub'a `CancelBuild(buildId)` metodu eklenmeli
  2. Agent'ta cancel listener eklenmeli
  3. `UpdateBuildStatusAsync`'te `Cancelled` → başka status geçişi engellemeli

### 2.3 Agent: Unity Process Stdout Deadlock
- **Dosya:** `src/BuildAgent/Services/UnityBuildRunner.cs:138-157`
- **Sorun:** `RedirectStandardOutput = true` ve `RedirectStandardError = true` ayarlanmış ama stream'ler **okunmuyor** (log monitoring dosyadan yapılıyor). OS buffer dolunca Unity process **takılır** (deadlock).
- **Etki:** Build'ler rastgele ve açıklanamaz şekilde donar.
- **Çözüm:** Ya redirect'leri kaldır (`false` yap), ya da `process.BeginOutputReadLine()` / `process.BeginErrorReadLine()` çağır.

### 2.4 Agent: Build Cancellation Dead Code
- **Dosya:** `src/BuildAgent/Services/UnityBuildRunner.cs:158-169`
- **Sorun:** `Task.Delay(1000, cancellationToken)` token cancel olunca `OperationCanceledException` fırlatır. İç döngüdeki `IsCancellationRequested` kontrolüne **asla ulaşılamaz**. `process.Kill(true)` hiçbir zaman çağrılmaz.
- **Çözüm:** `process.WaitForExitAsync(cancellationToken)` kullanılmalı, cancel olduğunda process kill edilmeli.

### 2.5 Agent: MonitorLogFileAsync Await Edilmiyor
- **Dosya:** `src/BuildAgent/Services/UnityBuildRunner.cs:154`
- **Sorun:** Log monitor task'ı `await` edilmiyor. Exception fırlatırsa yutulur. Build bittiğinde 2 saniyelik delay ile "muhtemelen bitmiştir" varsayılıyor.
- **Çözüm:** Process exit sonrası `await logMonitorTask` yapılmalı.

---

## 3. Race Condition ve Eşzamanlılık Sorunları

### 3.1 Build Number Üretiminde TOCTOU
- **Dosya:** `src/Backend/Services/BuildQueueService.cs:112-138`
- **Sorun:** İki eşzamanlı build request'i aynı `lastBuild.BuildNumber`'ı okuyabilir ve aynı build number'ı üretebilir. DB'deki unique index bunu yakalar ama `DbUpdateException` olarak yüzeye çıkar (generic 500 hatası).
- **Çözüm:** DB-level sequence veya `SELECT FOR UPDATE` + retry mekanizması.

### 3.2 Default Pipeline/Template Atamada Race
- **Dosya:** `src/Backend/Controllers/PipelineController.cs:131-137`
- **Dosya:** `src/Backend/Controllers/BuildTemplateController.cs:112-115`
- **Sorun:** "Eski default'ları false yap → yeniyi true yap" işlemi transaction içinde değil. Eşzamanlı request'ler birden fazla default bırakabilir.
- **Çözüm:** Transaction wrapper eklemek.

### 3.3 Agent `_isProcessing` Synchronized Değil
- **Dosya:** `src/BuildAgent/Services/BuildService.cs:57,64,88`
- **Sorun:** Plain `bool` field farklı thread'lerden okunuyor/yazılıyor. `volatile` veya `Interlocked` kullanılmıyor.
- **Çözüm:** `volatile` keyword eklemek veya `Interlocked.Exchange` kullanmak.

---

## 4. Performans Sorunları

### 4.1 N+1 Query: ProjectController.GetAll
- **Dosya:** `src/Backend/Controllers/ProjectController.cs:81-93`
- **Sorun:** `Include(p => p.Builds)` tüm project'lerin **tüm build'lerini** belleğe yüklüyor — sadece `Count` ve `SuccessCount` için. 500 build olan bir projede 500 obje yüklenir.
- **Çözüm:** SQL-level `GroupBy` + `Count` projection kullanılmalı.

### 4.2 N+1 Query: ProjectController.Update Response
- **Dosya:** `src/Backend/Controllers/ProjectController.cs:217-219`
- **Sorun:** Update response'unda da tüm build'ler tekrar yükleniyor.
- **Çözüm:** Aynı şekilde aggregate query.

### 4.3 Build Log Endpoint'inde Pagination Yok
- **Dosya:** `src/Backend/Controllers/BuildController.cs:196-218`
- **Sorun:** `var logs = await query.ToListAsync()` — tüm log satırları tek seferde. Unity build'leri onbinlerce satır üretir.
- **Çözüm:** Pagination + cursor-based polling.

### 4.4 Build Log "after" Parametresi Offset-Based
- **Dosya:** `src/Backend/Controllers/BuildController.cs:204-207`
- **Sorun:** `query.Skip(after.Value)` kullanılıyor. Yeni log eklenirken offset kayar — log satırları atlanır veya tekrarlanır.
- **Çözüm:** Cursor-based (last log ID veya timestamp).

### 4.5 Unbounded pageSize
- **Dosya:** `src/Backend/Controllers/BuildController.cs:37`
- **Sorun:** `pageSize` parametresine üst limit yok. `pageSize=1000000` ile tüm tablo çekilebilir.
- **Çözüm:** `Math.Min(pageSize, 100)` gibi bir cap.

### 4.6 Agent: Log Dosyasının Tamamını Okuyor
- **Dosya:** `src/BuildAgent/Services/UnityBuildRunner.cs:323-344`
- **Sorun:** `File.ReadAllLinesAsync(logPath)` — Unity log'ları yüzlerce MB olabilir.
- **Çözüm:** Dosya sonundan geriye okuma (`FileStream` + `SeekOrigin.End`).

---

## 5. Veritabanı Sorunları

### 5.1 Eksik Index'ler
- **Dosya:** `src/Backend/Data/AppDbContext.cs`
- **Eksik index'ler:**
  - `Build.Status` — cleanup ve filtreleme sorguları full table scan yapıyor
  - `Build.CreatedAt` — sıralama sorguları yavaş
  - `BuildLog.Timestamp` — log sıralama sorguları yavaş
- **Çözüm:** `HasIndex()` eklemek.

### 5.2 EnsureCreated — Migration Desteği Yok
- **Dosya:** `src/Backend/Program.cs:132`
- **Sorun:** `context.Database.EnsureCreated()` schema'yı bir kez oluşturur, güncellenmez. Model değişikliklerinde production DB'ler uyumsuz kalır.
- **Çözüm:** EF Core Migrations'a geçiş.

### 5.3 Cascade Delete Tehlikesi
- **Dosya:** `src/Backend/Data/AppDbContext.cs:46,62`
- **Sorun:** Project silmek → tüm Build'ler silinir → tüm BuildLog'lar silinir. Soft-delete veya archive mekanizması yok. Active build varken project silinebilir.
- **Çözüm:** Active build kontrolü + soft-delete mekanizması.

---

## 6. API Tasarım Sorunları

### 6.1 DTO Validation Yok
- **Dosya:** Tüm `Models/DTOs/` dosyaları
- **Sorun:** Hiçbir DTO'da `[Required]`, `[MaxLength]`, `[Range]` attribute'leri yok.
- **Etki:** Null username ile login, 10MB string name ile project oluşturma mümkün.
- **Çözüm:** DataAnnotations validation eklemek.

### 6.2 Build Filtreleme Eksik
- **Dosya:** `src/Backend/Controllers/BuildController.cs:37`
- **Sorun:** Sadece `projectId` filtresi var. Status, branch, tarih aralığı, tetikleyen kullanıcı filtreleri yok.
- **Çözüm:** Query parametreleri eklemek.

### 6.3 Tutarsız 404 Response'ları
- **Sorun:** Bazı controller'lar `NotFound()` (boş body), bazıları `NotFound(new { message = "..." })` döndürüyor.
- **Çözüm:** Tutarlı error response format'ı.

### 6.4 Pipeline Create/Update Response'ları Eksik Veri
- **Dosya:** `src/Backend/Controllers/PipelineController.cs:154,205`
- **Sorun:** Response'ta `ProcessCount = 0` ve `CreatedByUsername = null` dönüyor çünkü navigation property'ler yüklenmemiş.

### 6.5 User ve Template Listelerinde Pagination Yok
- **Dosya:** `src/Backend/Controllers/UserController.cs:23`
- **Dosya:** `src/Backend/Controllers/BuildTemplateController.cs:41`

---

## 7. Eksik Middleware ve Altyapı

| Eksik | Açıklama | Öncelik |
|-------|----------|---------|
| **HTTPS Enforcement** | `UseHttpsRedirection()` yok — credential'lar plaintext gidebilir | Yüksek |
| **Rate Limiting** | Login endpoint'i brute-force'a açık | Yüksek |
| **Global Exception Handler** | Production'da tutarsız 500 hataları | Orta |
| **Request Logging** | Audit trail yok — kim ne yaptı bilinemez | Orta |
| **CORS Konfigürasyonu** | Hardcoded `localhost:3000` — production'da yapılandırılamaz | Orta |
| **Health Check** | DB connectivity kontrol etmiyor — her zaman "healthy" | Düşük |

---

## 8. Kod Organizasyonu ve Kalite

### 8.1 DTO'lar Controller İçinde Tanımlı
- **Dosya:** `src/Backend/Controllers/SettingsController.cs:258-328`
- **Sorun:** Notification ve Steam settings DTO'ları controller dosyasının altında tanımlı.
- **Çözüm:** `Models/DTOs/` klasörüne taşımak.

### 8.2 Service Locator Anti-Pattern
- **Dosya:** `src/Backend/Controllers/BuildController.cs:260-263`
- **Sorun:** `HttpContext.RequestServices.GetRequiredService<>()` kullanılıyor, `PlatformUploaderFactory` bypass ediliyor.
- **Çözüm:** Factory'yi constructor injection ile kullanmak.

### 8.3 DateTime Tutarsızlığı
- **Dosya:** `src/Backend/Services/BuildCleanupService.cs:54`
- **Sorun:** `DateTime.Now` (local time) kullanılıyor, diğer her yer `DateTime.UtcNow`. DST geçişlerinde cleanup saati kayar.
- **Çözüm:** `DateTime.UtcNow` kullanmak.

### 8.4 LogLevel Enum Adı Çakışması
- **Dosya:** `src/Backend/Models/BuildLog.cs:3`
- **Sorun:** Custom `LogLevel` enum'u `Microsoft.Extensions.Logging.LogLevel` ile çakışıyor. `BuildHub.cs:60`'ta `Models.LogLevel` ile disambiguate etmek gerekiyor.

---

## 9. Dashboard (Frontend) Sorunları

### 9.1 SignalR Token Stale Closure
- **Dosya:** `src/Dashboard/lib/signalr.ts:62-80`
- **Sorun:** `accessTokenFactory` token'ı connection kurulurken yakalıyor (`const token = getToken()`). Reconnect'te eski/expired token kullanılır.
- **Çözüm:** `accessTokenFactory: () => getToken() || ''` (her seferinde taze token)

### 9.2 Reconnect'te Build Group Kaybolur
- **Dosya:** `src/Dashboard/lib/signalr.ts:101-104`
- **Sorun:** `onreconnected` handler boş. Aktif build group subscription'ları kaybolur.
- **Çözüm:** `onreconnected` içinde aktif group'lara tekrar join.

### 9.3 Dashboard Stats Yanıltıcı
- **Dosya:** `src/Dashboard/app/dashboard/page.tsx:51-55`
- **Sorun:** Success/fail count'lar son 100 build'den hesaplanıyor ama total count tüm build'lerden. "Total: 500, Successful: 67" gibi tutarsız rakamlar.
- **Çözüm:** Backend'den aggregate stats endpoint'i.

### 9.4 Running Build Count Çift Azalma
- **Dosya:** `src/Dashboard/app/dashboard/page.tsx:78-85`
- **Sorun:** `useBuildStatusUpdated` ve `useBuildCompleted` ikisi de running count'u azaltıyor → çift azalma.
- **Çözüm:** Count'u array length'ten derive etmek.

### 9.5 JWT localStorage'da — XSS Riski
- **Dosya:** `src/Dashboard/lib/auth.ts:10,16`
- **Çözüm:** `HttpOnly` cookie tercih edilmeli.

### 9.6 useBuildGroup Race Condition
- **Dosya:** `src/Dashboard/lib/useSignalR.ts:81-91`
- **Sorun:** Connection henüz kurulmamışken `joinBuildGroup` çağrılıyor, sessizce başarısız oluyor.
- **Çözüm:** Connection ready olana kadar bekle, sonra join.

### 9.7 Error State Eksik
- Birçok sayfada fetch hatası sessizce yutulup boş görünüm gösteriliyor:
  - `NewBuildForm.tsx:156-159` — project fetch hatası
  - `dashboard/page.tsx:58-59` — stats fetch hatası
  - `BuildList.tsx:55-57` — build listesi hatası

### 9.8 Pagination Page Reset Eksik
- **Dosya:** `src/Dashboard/components/BuildList.tsx:64`
- **Sorun:** `projectId` değiştiğinde `page` sıfırlanmıyor. Yeni projede sayfa 3'te kalınca boş görünüm.

### 9.9 Kullanılmayan Kod
- `components/BuildProgress.tsx` — `builds/[id]/page.tsx` tarafından replace edilmiş, kullanılmıyor
- `projects/page.tsx:32-37` — `DialogComponent` wrapper tanımlı ama kullanılmamış

### 9.10 Role Mapping Tekrarı
- `['Viewer', 'Developer', 'Admin']` mapping'i 4 farklı dosyada tekrarlanmış
- Tek bir constants dosyasından export edilmeli

### 9.11 Accessibility Eksiklikleri
- Icon-only button'larda `aria-label` yok
- Build progress bar renk ile durum bildiriyor — renk körlüğü desteği yok
- Login form'da `autoComplete` attribute'leri yok
- Build listesi `<Link>` içinde `<div>` — semantik olarak doğru değil

---

## 10. Build Agent Sorunları

### 10.1 Hub Çağrıları Koruma Altında Değil
- **Dosya:** `src/BuildAgent/Services/AgentHubClient.cs:78-101`
- **Sorun:** `UpdateBuildStatusAsync`, `AddBuildLogAsync` vb. connection state kontrolü yapmadan doğrudan çağırılıyor. Bağlantı kopukken `InvalidOperationException` fırlatır.
- **Çözüm:** Connection state check + try-catch + local buffering/retry.

### 10.2 Reconnect Sonrası Build Recovery Yok
- **Dosya:** `src/BuildAgent/Services/AgentHubClient.cs:31-35`
- **Sorun:** `Reconnected` event'inde sadece `RegisterAgentAsync` çağrılıyor. Devam eden build'in durumu backend'e bildirilmiyor.
- **Çözüm:** Reconnect'te aktif build durumunu raporlamak.

### 10.3 Reconnect Policy 4 Denemede Bitiyor
- **Dosya:** `src/BuildAgent/Services/AgentHubClient.cs:22`
- **Sorun:** Default policy 0s, 2s, 5s, 10s sonra vazgeçiyor. Build sırasında bağlantı kaybolursa ~17 saniye sonra kalıcı olarak kesilir.
- **Çözüm:** Sonsuz retry policy (exponential backoff ile).

### 10.4 Unity Version Fallback Tehlikeli
- **Dosya:** `src/BuildAgent/Services/UnityBuildRunner.cs:233-245`
- **Sorun:** Exact version bulunamazsa major version ile eşleşen herhangi bir versiyon kullanılıyor. `2022.3.0f1` yerine `2022.1.0f1` ile build yapılabilir.
- **Çözüm:** Belirgin warning log'u + yapılandırılabilir fallback politikası.

### 10.5 Path Traversal Riski
- **Dosya:** `src/BuildAgent/Services/UnityBuildRunner.cs:51`
- **Sorun:** `job.ProjectName` dosya yolunda sanitize edilmeden kullanılıyor. `../../../etc/passwd` gibi bir isim path traversal'a yol açar.
- **Çözüm:** `Path.GetFullPath` + base path validation.

### 10.6 Git Branch İsmi Shell Injection
- **Dosya:** `src/BuildAgent/Services/GitService.cs:102`
- **Sorun:** Branch adı doğrudan git command string'ine gömülüyor.
- **Çözüm:** `ProcessStartInfo.ArgumentList` kullanımı.

### 10.7 Git Clean Yetersiz
- **Dosya:** `src/BuildAgent/Services/GitService.cs:88-91`
- **Sorun:** `git clean -fdx` yapılıyor ama `git reset --hard HEAD` yok. Locally modified tracked dosyalar önceki build'den kalır.
- **Çözüm:** `git reset --hard HEAD` + `git clean -fdx`.

### 10.8 Disk Space Pre-Check Yok
- **Dosya:** `src/BuildAgent/Services/UnityBuildRunner.cs:111-112`
- **Sorun:** Build başlamadan önce disk alanı kontrol edilmiyor. Build yarıda kalabilir.
- **Çözüm:** Minimum boş alan kontrolü.

### 10.9 BackendApiClient HttpClient Factory Kullanmıyor
- **Dosya:** `src/BuildAgent/Services/BackendApiClient.cs:13-17`
- **Sorun:** `new HttpClient()` ile oluşturulmuş — DNS değişikliklerini almaz, socket exhaustion riski.
- **Çözüm:** `IHttpClientFactory` kullanımı.

---

## 11. Eklenebilecek Özellikler

### Yüksek Öncelik
| # | Özellik | Açıklama |
|---|---------|----------|
| 1 | **Build Retry** | Başarısız build'i tek tıkla tekrar başlatma |
| 2 | **Gerçek Build Cancel** | SignalR üzerinden agent'a cancel sinyali |
| 3 | **Build Log Pagination** | Cursor-based polling ile verimli log akışı |
| 4 | **Build Filtreleme** | Status, branch, tarih, kullanıcı filtreleri |
| 5 | **Backend Aggregate Stats** | Dashboard için toplam success/fail count endpoint'i |
| 6 | **GitHub Webhook** | Push event'inde otomatik build tetikleme |
| 7 | **Disk Space Pre-Check** | Agent'ta build öncesi alan kontrolü |

### Orta Öncelik
| # | Özellik | Açıklama |
|---|---------|----------|
| 8 | **Email Notifications (SMTP)** | Modeller var, implementasyon yok |
| 9 | **Build Output Download** | Artifact'leri dashboard'dan indirme |
| 10 | **Token Refresh** | JWT expire graceful handling |
| 11 | **Audit Log** | Kim ne yaptı kayıtları |
| 12 | **Global Exception Handler** | Tutarlı production hata yanıtları |
| 13 | **Build Comparison** | İki build arasındaki farklar (süre, boyut, log diff) |

### Düşük Öncelik
| # | Özellik | Açıklama |
|---|---------|----------|
| 14 | **Build Analytics** | Ortalama süre, başarı oranı grafikleri |
| 15 | **Paralel Build** | Birden fazla agent ile eşzamanlı build |
| 16 | **Docker Deployment** | Containerized kurulum |
| 17 | **Dark/Light Tema** | Şu an sadece dark |
| 18 | **AssetSettings Process** | Enum'da var, implementasyonu yok |
| 19 | **EF Core Migrations** | EnsureCreated'dan geçiş |
| 20 | **Accessibility** | aria-label, renk körlüğü desteği |

---

## 12. Windows Uyumluluk Notları

Windows ana hedef platform olduğu için dikkat edilmesi gereken noktalar:

### 12.1 Dosya Yolu Sorunları
- `Path.Combine` Windows'ta backslash (`\`) üretir — JSON ve URL'lerde sorun olabilir
- `start.sh` sadece Unix/macOS'ta çalışır — Windows için `start.bat` veya `start.ps1` gerekli
- Unity Hub default path: `C:\Program Files\Unity\Hub\Editor` (doğru ayarlanmış)

### 12.2 Process Execution
- `GitService.cs` ve `GitApiService.cs`'deki shell komutları Windows uyumlu olmalı
- `process.Kill(true)` (kill entire process tree) .NET 6'da Windows'ta çalışır
- Steam VDF dosyalarındaki path'ler Windows format'ında olmalı

### 12.3 SteamCMD
- Windows'ta default path: `C:\steamcmd\steamcmd.exe`
- Steam Guard prompt Windows'ta farklı davranabilir
- `SteamUploader.cs`'teki path handling'in Windows'ta test edilmesi gerekli

### 12.4 File Locking
- Windows'ta dosya lock'ları daha agresif — Unity Library klasörü lock olabilir
- `git clean` sırasında lock hatalarına dikkat
- Build output dosyaları antivirus tarafından lock'lanabilir

### 12.5 .NET 6 Runtime
- Windows'ta self-contained publish için: `dotnet publish -c Release -r win-x64`
- Windows Service olarak çalıştırma için `BackgroundService` yapısı zaten mevcut

### 12.6 Port ve Firewall
- `localhost:5000` ve `localhost:3000` Windows Firewall'da açık olmalı
- Kestrel'in Windows'ta binding yapılandırması kontrol edilmeli

---

## 13. Test Planı

### Aşama 1: Temel Çalışma Testi (Windows)

```
[ ] Backend başlatma (dotnet run)
    [ ] SQLite DB oluşturuluyor mu?
    [ ] Admin seed çalışıyor mu?
    [ ] Swagger UI açılıyor mu? (http://localhost:5000/swagger)
    [ ] Health check endpoint çalışıyor mu?

[ ] Dashboard başlatma (npm run dev)
    [ ] Login sayfası açılıyor mu?
    [ ] Admin ile giriş yapılabiliyor mu?
    [ ] Dashboard stats gösteriliyor mu?

[ ] Build Agent başlatma (dotnet run)
    [ ] SignalR hub'a bağlanıyor mu?
    [ ] Agent kaydı başarılı mı?
    [ ] Console output doğru mu?
```

### Aşama 2: Core İş Akışı Testi

```
[ ] Project Yönetimi
    [ ] Project oluşturma
    [ ] Project düzenleme
    [ ] Project silme
    [ ] Project listesi

[ ] Build İş Akışı
    [ ] Build başlatma (Mono backend)
    [ ] Build başlatma (IL2CPP backend)
    [ ] Build progress tracking (SignalR)
    [ ] Build log streaming
    [ ] Build cancel (mevcut haliyle)
    [ ] Build tamamlanma

[ ] Pipeline
    [ ] Pipeline oluşturma
    [ ] Process ekleme (her tip)
    [ ] Process sıralama
    [ ] Script generation preview
    [ ] Pipeline ile build

[ ] Template
    [ ] Template oluşturma
    [ ] Template'ten build başlatma
```

### Aşama 3: Entegrasyon Testi

```
[ ] Git Integration
    [ ] Branch listeleme
    [ ] Clone işlemi
    [ ] Branch checkout

[ ] Steam Integration
    [ ] Settings kaydetme
    [ ] Connection test
    [ ] Build upload

[ ] Notifications
    [ ] Discord webhook test
    [ ] Slack webhook test
    [ ] Custom webhook test

[ ] User Management
    [ ] User oluşturma (her role)
    [ ] Role-based access control
```

### Aşama 4: Edge Case Testi

```
[ ] Eşzamanlı build request
[ ] Backend restart sırasında agent davranışı
[ ] Network kesilmesi ve reconnect
[ ] Çok büyük log dosyaları
[ ] Disk doluluk senaryosu
[ ] Geçersiz Unity version
[ ] Geçersiz Git URL
```

---

## Özet Skor Tablosu

| Alan | Durum | Öncelik |
|------|-------|---------|
| **Güvenlik** | 7 kritik açık | Hemen düzeltilmeli |
| **Doğruluk** | 5 kritik hata (cancel, completion, deadlock) | Hemen düzeltilmeli |
| **Race Condition** | 3 sorun | Build number kritik, diğerleri orta |
| **Performans** | 6 sorun | N+1 ve pagination kritik |
| **Veritabanı** | 3 sorun | Index ve migration orta vadede |
| **API Tasarım** | 5 sorun | Validation hemen, diğerleri orta vadede |
| **Middleware** | 6 eksik | HTTPS ve rate limiting öncelikli |
| **Kod Kalite** | 4 sorun | Düşük öncelik |
| **Dashboard** | 11 sorun | SignalR sorunları öncelikli |
| **Build Agent** | 9 sorun | Deadlock ve cancel kritik |

---

> **Sonraki Adım:** Windows makinesinde test etmek. Eğer çalışmıyorsa, hataları düzeltip çalışır hale getirmek. Çalışıyorsa, bu rapordaki sorunları öncelik sırasına göre çözmek.
