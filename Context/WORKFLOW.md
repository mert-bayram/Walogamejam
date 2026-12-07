# Paralel çalışma akışı

1. Her oturumda `AGENTS.md` başlangıç adımlarını uygula; `git status` ve uzak branch durumunu kontrol et. `git fetch` yalnız uzak referansları yeniler, yerel branch'i birleştirmez.
2. `TASKS.md` içinden sahibi belli, kapsamı açık görevi seç. Eksik kararları ve sahiplik çakışmalarını insanlarla netleştir. Ayrıntı gerekiyorsa ayrı görev dosyası aç.
3. Her geliştirici kendi kısa ömürlü branch'inde çalışsın; örnek ad `task/<task-id>-<kisa-ad>`. Branch adları ve sahipler ekipçe belirlenir. Ortak dosya değişikliklerini önceden koordine edin.
4. Kodla ilgili task, contract ve sistem bağlamını aynı değişiklikte güncelle. Küçük, gözden geçirilebilir commit ve PR kullan. Secret ekleme.
5. PR'de kapsamı, test/build sonucunu, bilinmeyenleri, contract etkisini ve gerekli handoff'u yaz. Başka geliştiricinin işine etkisi varsa `Handoffs/` altında kısa devir kaydı oluştur.
6. Birleştirme öncesi güncel uzak durumu ve çakışmaları incele. Merge/rebase veya çözüm sırasında kullanıcı değişikliklerini koru. Birleştirme ve push için yetki kuralına uy.
7. Görev tamamlanınca kabul ölçütlerini doğrula, task durumunu güncelle, `CURRENT_STATE.md` dosyasına yalnız anlamlı ve doğrulanmış sonucu yansıt.

Sistem sahipliği yalnız koordinasyon sağlar. Acil Game Jam kararlarında belgeleri kısa tut; oyunun çalışması önceliklidir.
