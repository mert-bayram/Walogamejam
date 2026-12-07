# Görev index'i

Durumlar: `BACKLOG`, `READY`, `IN_PROGRESS`, `BLOCKED`, `REVIEW`, `DONE`, `CANCELLED`. `DONE` yalnız kabul ölçütleri sağlanınca kullanılır; test edilemeyen koşulları açıkça yazın.

| Task ID | Title | Owner | Priority | Status | Dependencies | Task file |
| --- | --- | --- | --- | --- | --- | --- |

Henüz görev veya sahip ataması yapılmadı. Ayrıntı gerektiğinde `Tasks/TEMPLATE.md` dosyasını `Tasks/TASK-<benzersiz-id>.md` olarak kopyalayın ve bu index'e ekleyin. Paralel çalışmada çakışmayı önlemek için geliştirici/sistem prefix'i kullanılabilir (örnek: `TASK-DEV-A-001`, `TASK-DEV-B-001`); bunlar gerçek atama değildir.
