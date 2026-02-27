# Apache Kafka 3.6.1 - Windows KRaft Kurulumu

Windows 10 üzerinde Apache Kafka 3.6.1 (Scala 2.13) KRaft standalone kurulumu.

## Gereksinimler

- Java 17
- Windows 10 (CMD veya PowerShell)

## Kurulum

1. [Kafka 3.6.1](https://archive.apache.org/dist/kafka/3.6.1/kafka_2.13-3.6.1.tgz) indir
2. `C:\dev\kafka` altına çıkar: `tar -xzf kafka_2.13-3.6.1.tgz`
3. `config/server-local.properties.example` dosyasını `kafka_2.13-3.6.1/config/kraft/server-local.properties` olarak kopyala
4. `log.dirs` yolunu KAFKA_HOME'a göre ayarla
5. İlk kurulumda storage format: `bin\windows\kafka-storage.bat format -c config\kraft\server-local.properties -t <UUID>`
   - UUID: `bin\windows\kafka-storage.bat random-uuid`

Detaylı adımlar için [KAFKA_KULLANIM.md](KAFKA_KULLANIM.md) dosyasına bakın.

## Hızlı Başlangıç

```cmd
cd /d C:\dev\kafka\kafka_2.13-3.6.1

REM Kafka başlat
bin\windows\kafka-server-start.bat config\kraft\server-local.properties

REM Yeni CMD: Topic oluştur
bin\windows\kafka-topics.bat --create --topic test --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1

REM Consumer
bin\windows\kafka-console-consumer.bat --topic test --from-beginning --bootstrap-server localhost:9092

REM Producer (başka CMD)
bin\windows\kafka-console-producer.bat --topic test --bootstrap-server localhost:9092
```
