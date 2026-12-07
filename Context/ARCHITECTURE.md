# Teknik mimari

Unity seçildi; sürüm, render pipeline, paketler ve oyun mimarisi henüz belirlenmedi. Unity projesi henüz oluşturulmadı. Kararlar alındıkça kısa ve doğrulanabilir bilgi girin. Bir sistemin ayrıntısı gerekiyorsa `Systems/` altında ayrı dosya açın.

| Alan | Durum |
| --- | --- |
| Oyun motoru ve versiyonu | Unity; sürüm NOT_DECIDED |
| Programlama dili | C# (Unity scriptleri); sürüm/ek araçlar TBD |
| Kullanılan teknolojiler | Unity; paketler ve ek teknolojiler NOT_DECIDED |
| Proje klasör yapısı | Unity projesi oluşturulunca `Assets/`, `Packages/`, `ProjectSettings/` kökte tutulacak; `Assets/` iç düzeni TBD |
| Sistemlerin genel mimarisi | TBD |
| Sistem sorumlulukları | TBD |
| Sistem sahipleri | NOT_DECIDED |
| Sistem bağımlılıkları | TBD |
| Veri akışı | TBD |
| Event ve iletişim mimarisi | TBD |
| Scene veya level yönetimi | TBD |
| Input yönetimi | TBD |
| Game state yönetimi | TBD |
| UI mimarisi | TBD |
| Asset yönetimi | TBD |
| Build ve packaging süreçleri | TBD |
| Teknik kısıtlamalar | TBD |
| Açık teknik sorular | Unity sürümü, hedef platform, paketler, render pipeline ve mimari kararları bekleniyor. |

## Unity ve Git çalışma kuralları

- Unity projesi açıldığında `Assets/`, `Packages/`, `ProjectSettings/` ve asset/klasör `.meta` dosyalarını birlikte sürüm kontrolüne alın. `Library/`, `Temp/`, `UserSettings/` ve diğer üretilen dosyalar `.gitignore` kapsamındadır.
- Ekip aynı Unity Editor sürümünü `ProjectSettings/ProjectVersion.txt` üzerinden kullansın. Sürüm yükseltmesini ortak değişiklik olarak koordine edin; burada önceden sürüm uydurmayın.
- Unity Editor'da **Visible Meta Files** ve **Force Text** ayarlarını doğrulayın. Asset taşıma/yeniden adlandırmada eşleşen `.meta` dosyasını koruyun.
- Sahne, prefab ve diğer ortak asset'leri aynı anda düzenleyen kişiler değişiklikleri önceden koordine etsin. Merge conflict'i Unity içeriğini anlayarak çözün; açılış/Play Mode doğrulaması yapın.
- Yeni mekanikleri mümkün olduğunca ayrı bileşen ve açık contract sınırlarıyla kurun. Somut oyun yapısı belli olmadan sistem, klasör veya soyutlama icat etmeyin.
