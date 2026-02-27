# Apache Kafka 3.6.1 (KRaft) - Kurulum Tamamlandı

## Çalışma dizini (KAFKA_HOME)

```
C:\dev\kafka\kafka_2.13-3.6.1
```

Her CMD/PowerShell penceresinde önce bu dizine geç:

```cmd
cd /d C:\dev\kafka\kafka_2.13-3.6.1
```

---

## 1) Kafka'yı başlat

```cmd
cd /d C:\dev\kafka\kafka_2.13-3.6.1
bin\windows\kafka-server-start.bat config\kraft\server-local.properties
```

Bu pencere **açık kalmalı** – broker burada çalışır.

---

## 2) Topic oluştur (ilk kez veya yeni topic için)

```cmd
cd /d C:\dev\kafka\kafka_2.13-3.6.1
bin\windows\kafka-topics.bat --create --topic test --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
```

---

## 3) Producer ve Consumer

**Consumer** (mesajları dinler – bu pencere açık kalsın):

```cmd
cd /d C:\dev\kafka\kafka_2.13-3.6.1
bin\windows\kafka-console-consumer.bat --topic test --from-beginning --bootstrap-server localhost:9092
```

**Producer** (mesaj gönderir – yeni CMD aç):

```cmd
cd /d C:\dev\kafka\kafka_2.13-3.6.1
bin\windows\kafka-console-producer.bat --topic test --bootstrap-server localhost:9092
```

Producer açıldıktan sonra mesaj yazıp Enter'a bas; consumer penceresinde görünecektir.

---

## Pencere düzeni

| Pencere | Komut | Durum |
|---------|-------|-------|
| 1 | `kafka-server-start.bat` | Sürekli açık |
| 2 | `kafka-console-consumer.bat` | Mesaj beklerken açık |
| 3 | `kafka-console-producer.bat` | Mesaj gönderirken açık |

---

## Notlar

- **Port 9092** doluysa: `config\kraft\server-local.properties` içinde `listeners` ve `advertised.listeners` portlarını değiştir (örn. 9094), test komutlarında da aynı portu kullan.
- **Config**: `config\kraft\server-local.properties`
- **Data**: `C:\dev\kafka\kafka_2.13-3.6.1\data\logs`
