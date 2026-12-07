# AI çalışma protokolü

Bu repository iki geliştirici ve bağımsız AI agent'ları için ortak, sürümlü proje hafızasıdır. Önceki sohbetler veya yerel hafıza ortak bilgi sayılmaz. Oyun motoru, tema, tasarım ve görev sahipleri kararlaştırılmadı.

## Oturum başlangıcı

1. `AGENTS.md`, `Context/INDEX.md`, `Context/CURRENT_STATE.md` ve `Context/TASKS.md` dosyalarını oku.
2. `git status --short --branch`, `git branch -vv` ve `git remote -v` ile yerel durumu kontrol et. Uygunsa `git fetch` yapıp uzak branch ile farkı incele; fetch yerel branch'i güncellemez.
3. Görevi, Task ID'sini ve sahibini belirle. `INDEX.md` yardımıyla yalnızca ilgili bağlam dosyalarını, ardından ilgili kaynak kodu oku.
4. Eksik veya çelişkili bilgi varsa geliştirmeden önce kullanıcıya bildir.

## Bilginin kaynağı

- Uygulanmış davranış için kaynak kod; onaylı tasarım hedefi için `GAME_DESIGN.md`; teknik kararlar için `DECISIONS.md`; sistemler arası arayüzler için `CONTRACTS.md` esas alınır. Çelişkiyi raporla, sessizce çözme.
- Planlanan, uygulanmış ve doğrulanmış durumları ayır. Test edilmemiş işi doğrulanmış gösterme. Repo dışı kararları ortak karar sayma.
- Bütün context dosyalarını her görevde okuma veya değiştirme. Değişen kodla ilişkili context'i mümkünse aynı commit'te tut.

## Sahiplik ve entegrasyon

- Her görevin benzersiz ID'si ve sahibi olmalı. Atanmış işi veya başka geliştiricinin sistemini izinsiz üstlenme; kapsam dışı refactoring ve gereksiz bağımlılık ekleme.
- Ortak dosya ve birden fazla sistemi etkileyen işleri koordine et. Sahiplik erişim kilidi değildir.
- Public interface, imza, event, veri yapısı, enum, ortak sınıf, bağımlılık ve iletişim değişikliklerini `CONTRACTS.md` üzerinden koordine et. Breaking change için ihtiyacı ve etkilenen sistemleri yaz, öneri olarak kaydet, kullanıcı onayı ve ekip koordinasyonu sonrası uygula; ardından contract ve sistem belgelerini güncelle.

## Görev bitişi

Değişiklikleri incele; mümkünse build/test çalıştır ve sonucu kaydet. Yalnız etkilenen görev, sistem, durum, karar, hata ve handoff dosyalarını güncelle. Diğer geliştiriciyi etkileyen değişiklik için handoff oluştur. `DONE` yalnız kabul ölçütleri karşılanınca kullanılır.

## Git güvenliği

Başlamadan önce status kontrol et. Kullanıcının commit edilmemiş değişikliklerini silme. Yetkisiz force push, hard reset, branch silme, commit, push veya merge yapma. Çakışmaları anlamadan çözme. Secret veya credential commit etme. Güncel olmayan context riskini bildir. Pull, merge ve rebase öncesinde yerel değişiklikleri ve yetkiyi dikkate al.

## Game Jam önceliği

Çalışan oyun > temel gameplay loop > sistem uyumu > stabilite > teslim tarihi > sürdürülebilirlik > ek özellik/polish. Gereksiz karmaşıklık, erken optimizasyon ve kapsam büyümesinden kaçın.
