# Paralel çalışma akışı

1. Her oturumda `AGENTS.md` başlangıç adımlarını uygula; `git status` ve uzak branch durumunu kontrol et. `git fetch` yalnız uzak referansları yeniler, yerel branch'i birleştirmez.
2. `TASKS.md` içinden sahibi belli, kapsamı açık görevi seç. Eksik kararları ve sahiplik çakışmalarını ilgili kişilerle netleştir. Ayrıntı gerekiyorsa ayrı görev dosyası aç. Ekip sayısı sınırlı değildir.
3. Her geliştirici kendi kısa ömürlü branch'inde çalışsın; örnek ad `task/<task-id>-<kisa-ad>`. Branch adları ve sahipler ekipçe belirlenir. Ortak dosya değişikliklerini önceden koordine edin.
4. Kodla ilgili task, contract ve sistem bağlamını aynı değişiklikte güncelle. Küçük, gözden geçirilebilir commit ve PR kullan. Secret ekleme.
5. PR'de kapsamı, Unity Editor/Play Mode/build/test sonucunu, bilinmeyenleri, contract etkisini ve gerekli handoff'u yaz. Başka geliştiricilerin işine etkisi varsa `Handoffs/` altında kısa devir kaydı oluştur.
6. Birleştirme öncesi güncel uzak durumu ve çakışmaları incele. Merge/rebase veya çözüm sırasında kullanıcı değişikliklerini koru. Birleştirme ve push için yetki kuralına uy.
7. Görev tamamlanınca kabul ölçütlerini doğrula, task durumunu güncelle, `CURRENT_STATE.md` dosyasına yalnız anlamlı ve doğrulanmış sonucu yansıt.

Sistem sahipliği yalnız koordinasyon sağlar. Acil Game Jam kararlarında belgeleri kısa tut; oyunun çalışması önceliklidir.

## Mekanik ve kapsam değişikliği

İlk kapsam ve mekanikler kararlaştırıldıktan sonra uygulamaya başlayın. Sonrasında yeni mekanik eklemek, var olanı değiştirmek veya çıkarmak mümkündür:

1. Mekanik kaydını ve görevini `PROPOSED`/`BACKLOG` olarak açın veya mevcut görevi güncelleyin. Oyuncu deneyimine katkısını ve istenen davranışı bir iki cümleyle yazın.
2. Core loop, MVP, kalan süre, etkilenen sistemler, sahneler/prefab'lar ve contract'lar üzerindeki etkiyi hızla değerlendirin. Gerekli sahiplerle konuşup önceliği seçin; küçük değişiklikler için uzun bir onay süreci kurmayın.
3. Ortak contract'ta breaking change varsa `CONTRACTS.md` ve `AGENTS.md` koordinasyon kuralını uygulayın. Görev kapsamını ve kabul ölçütlerini yeni karara göre güncelleyin.
4. Uygulama ile ilgili `GAME_DESIGN.md`, `ROADMAP.md` ve gerekiyorsa `DECISIONS.md` dosyalarını güncelleyin. Unity Editor/Play Mode veya uygun testle doğrulayın; `CURRENT_STATE.md` yalnız doğrulanmış mevcut durumu yansıtsın.

Yeni fikir, teslim riskini artırıyorsa `Should Have`/`Could Have` olarak ertelenebilir. Önceki kapsam kararı değiştirilebilir; geçmiş kararları silmek yerine gerekirse `DECISIONS.md` içinde yerine geçen kararı gösterin.
