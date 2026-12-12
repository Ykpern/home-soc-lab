# Tespit doğrulaması ve alarm analizi

Her kontrol için başlangıç ve bitiş saatini UTC olarak kaydet. Testleri ilgili uç noktada ayrı ayrı çalıştır. Aşağıdaki tablolarda beklenen sonuçlar verilir.

## 1. Sentetik olaylarla kural testi

Wazuh merkezi üzerinde, bu deponun kökünden her dosyayı ayrı ayrı `wazuh-logtest` girdisi olarak çalıştır. Phase 2 bölümünde çözümlenen alanları, Phase 3 bölümünde eşleşen kural kimliğini kontrol et. [Wazuh kural testi kılavuzu](https://documentation.wazuh.com/current/user-manual/ruleset/testing.html).

```bash
sudo /var/ossec/bin/wazuh-logtest < fixtures/windows-positive.json
sudo /var/ossec/bin/wazuh-logtest < fixtures/windows-negative.json
sudo /var/ossec/bin/wazuh-logtest < fixtures/ubuntu-positive.txt
sudo /var/ossec/bin/wazuh-logtest < fixtures/ubuntu-negative.txt
```

| Girdi | Beklenen özel kural |
|---|---|
| Windows pozitif | `100101` |
| Windows negatif | `100101` tetiklenmez |
| Ubuntu pozitif | `100102` |
| Ubuntu negatif | `100102` tetiklenmez |

Negatif kontrollerde yerleşik Wazuh kuralları ayrı sonuçlar üretebilir.

## 2. Uçtan uca Windows kontrolü

Windows VM'sinde bir PowerShell penceresinden çalıştır. Her komut yeni bir PowerShell işlemi başlatıp ekrana bir test metni yazar.

```powershell
# Pozitif kontrol
powershell.exe -NoProfile -Command "Write-Output 'SOC-LAB-WIN-01'"

# Negatif kontrol
powershell.exe -NoProfile -Command "Write-Output 'SOC-LAB-BASELINE'"

Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 1
    StartTime = (Get-Date).AddMinutes(-10)
} -MaxEvents 20 | Select-Object TimeCreated, Message
```

İki sürecin de Sysmon Event ID 1 olayını bul. Dashboard'da **Threat Hunting** zaman aralığını test penceresine getir ve `agent.name:"win-endpoint" AND rule.id:"100101"` filtresini kullan. Pozitif komutun `data.win.eventdata.commandLine` ve `processGuid` değerini yerel olayla karşılaştır. Negatif komut aynı özel kuralı tetiklememeli.

## 3. Uçtan uca Ubuntu kontrolü

Ubuntu VM'sindeki mevcut bir terminalden çalıştır.

```bash
# Pozitif kontrol
/usr/bin/bash -c 'printf "%s\n" SOC-LAB-LNX-01'

# Negatif kontrol
/usr/bin/true

sudo ausearch -k soclab_bash -ts recent -i
```

Pozitif çalıştırmanın audit seri numarasını, kullanıcı kimliğini ve işlem kimliğini kaydet. Dashboard'da `agent.name:"ubuntu-endpoint" AND rule.id:"100102"` filtresini kullan ve `data.audit.exe`, `data.audit.key`, `data.audit.success` alanlarını kontrol et. Bu kural aynı zaman aralığında başka Bash işlemlerini de yakalayabilir. Beklenen olayı zaman, PID ve mümkünse raw audit seri numarasıyla ayırt et. `/usr/bin/true` işlemi aynı özel kuralı tetiklememeli.

## 4. Triyaj ve kanıt

| Kontrol | Analistin kaydedeceği bilgi |
|---|---|
| Olay | UTC zaman, ajan, kural kimliği ve seviye |
| Windows | Kullanıcı, süreç ve üst süreç, komut satırı, Process GUID |
| Ubuntu | AUID/UID, PID/PPID, yürütülebilir dosya, audit anahtarı ve seri numarası |
| Bağlam | Planlanan test penceresi, operatör ve beklenen eylem ile karşılaştırma |
| Karar | Beklenen simülasyon, açıklama bekleyen etkinlik veya şüpheli etkinlik |

Test penceresinde olumlu alarm görünmezse önce uç noktanın yerel logunu ve ajan durumunu kontrol et. Yerel olay var ve ajan aktifse, özel kuralın yüklendiğini, dashboard zaman aralığını ve `/var/ossec/logs/alerts/alerts.json` dosyasındaki kayıtları kontrol et. Yönetici VM'sinde `sudo tail -n 100 /var/ossec/logs/alerts/alerts.json` ile son alarmları inceleyebilirsin.

ATT&CK etiketleri çalıştırılan yorumlayıcı tekniğini ifade eder. Olay kararını kullanıcı, komut ve çevresindeki telemetriyle ver. Canlı kanıtı yerel `evidence/` dizininde sakla; portföyde kullanacağın kayıtların kişisel alanlarını temizle.
