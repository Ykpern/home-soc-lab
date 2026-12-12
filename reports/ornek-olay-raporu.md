# Olay müdahale raporu · LAB-001

**Veri kaynağı** · Depodaki sentetik örnek olaylar

**Örnek sonuç** · Planlı test etkinliği

**Canlı Wazuh alarmı** · Bu raporda örnek beklenen kural eşleşmeleri kullanıldı.

| UTC | Uç nokta | Kanıt | Beklenen kural |
|---|---|---|---|
| 12 Aralık 2026 10:00:00 | win-endpoint | Sysmon 1, `powershell.exe`, `Write-Output SOC-LAB-WIN-01`, Process GUID sonu `0101` | `100101` · [T1059.001](https://attack.mitre.org/techniques/T1059/001/) |
| 12 Aralık 2026 10:05:00 | ubuntu-endpoint | audit seri no `201`, PID `2101`, AUID `1000`, `exe=/usr/bin/bash`, `success=yes`, `key=soclab_bash` | `100102` · [T1059.004](https://attack.mitre.org/techniques/T1059/004/) |

## Analiz

- **Windows.** Komut test işaretini konsola basıyor. Örnek olay, `WIN-ENDPOINT\labuser` hesabını ve `explorer.exe` üst sürecini gösteriyor. Analist canlı testte operatör ve test penceresini doğrular, aynı Process GUID ile ilişkili mevcut olayları kontrol eder.
- **Ubuntu.** Audit kaydı Bash'in başarıyla başlatıldığını gösteriyor. Komut argümanını doğrulamak için canlı sistemde aynı seri numarasına ait `EXECVE` veya `PROCTITLE` kaydı ve operatörün test notu incelenir. Rutin bakım görevleri de bu lab kuralını tetikleyebilir.
- **Etki.** Örnek kayıtların kapsamı süreç oluşturma ve çalıştırma. Kapsam dışındaki etkiyi değerlendirmek için ek telemetri gerekir.

## Müdahale ve kapanış

Planlı test operatörü ve zaman penceresi canlı çalışmada doğrulanırsa olayı **Beklenen simülasyon** olarak kapat. Zaman, kullanıcı veya komut uyuşmazsa komşu olayları incele ve kapsamı belirle. Yetkisiz etki bulgusu ortaya çıkarsa VM'yi ağdan ayırma kararını kayda geçir, ilgili kanıtı koru ve kapsamı doğruladıktan sonra temiz snapshot'tan kurtarma planını uygula.
