# Home SOC Lab

VirtualBox üzerinde çalışan Windows ve Ubuntu uç noktalarından Wazuh SIEM'e telemetri toplayan bir Blue Team laboratuvarı. Proje, olay üretimi, alarm doğrulama, analist triyajı ve MITRE ATT&CK eşlemesini uçtan uca çalışmak için tasarlandı.

```mermaid
flowchart LR
    W["Windows 11 · Sysmon · Wazuh agent"] -->|"TCP 1514 · Windows olayları"| M["Ubuntu · Wazuh server / indexer / dashboard"]
    L["Ubuntu · auditd · Wazuh agent"] -->|"TCP 1514 · Linux audit olayları"| M
    H["Ana bilgisayar · analist"] -->|"HTTPS 443"| M
```

| Senaryo | Telemetri | Wazuh kuralı | MITRE ATT&CK |
|---|---|---|---|
| WIN-01 · İşaretli PowerShell süreci | Sysmon Event ID 1 | `100101` | [T1059.001 · PowerShell](https://attack.mitre.org/techniques/T1059/001/) |
| LNX-01 · Başarılı Bash çalıştırma | auditd SYSCALL | `100102` | [T1059.004 · Unix Shell](https://attack.mitre.org/techniques/T1059/004/) |

1. [VirtualBox ve Wazuh kurulumunu tamamla](docs/kurulum.md).
2. [Pozitif ve negatif kontrolleri çalıştır, alarmları incele](docs/dogrulama.md).
3. [Örnek olay müdahale raporunu](reports/ornek-olay-raporu.md) incele ve canlı çalışma için [rapor şablonunu](reports/olay-sablonu.md) kullan.

Örnek olaylar sentetiktir. Canlı doğrulama için iki ajanın aktif görünmesi ve pozitif kontrollerin Wazuh dashboard'da beklenen kural ve ATT&CK kimliği ile görünmesi gerekir.
