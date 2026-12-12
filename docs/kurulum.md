# Laboratuvar kurulumu

## 1. VirtualBox ve ağ

Oracle VirtualBox, iki Ubuntu Server 24.04 x86-64 kurulumu için bir ISO ve Microsoft'tan edinilen bir Windows 11 x64 ISO'su kullan. Wazuh merkezi için aşağıdaki kaynaklar küçük kurulumlara yönelik [Wazuh Quickstart](https://documentation.wazuh.com/current/quickstart.html) tablosunu temel alır. Uç nokta disklerini dinamik ayırabilir, ana bilgisayarda üç VM ve snapshot için boş alan bırakabilirsin.

| VM | İşletim sistemi | vCPU / RAM / disk | Örnek host-only IP |
|---|---|---|---|
| wazuh-manager | Ubuntu Server 24.04 | 4 / 8 GiB / 50 GB | 192.168.56.10 |
| win-endpoint | Windows 11 x64 | 2 / 4 GiB / 64 GB | 192.168.56.20 |
| ubuntu-endpoint | Ubuntu Server 24.04 | 2 / 2 GiB / 25 GB | 192.168.56.30 |

1. VirtualBox **Tools → Network** bölümünde `192.168.56.0/24` örneği için host-only ağ oluştur. Ana bilgisayarın adresini `192.168.56.1/24` yap. DHCP'yi kapat veya sabit adresleri DHCP havuzu dışında tut. Ağ çakışırsa farklı bir özel alt ağ seç ve adresleri tüm adımlarda değiştir.
2. Üç VM'yi oluştur. Windows 11 için EFI, Secure Boot ve TPM 2.0 ayarlarını kullan. Her VM'de birinci adaptörü geçici NAT, ikinci adaptörü aynı host-only ağ olarak ayarla. Port yönlendirme ekleme.
3. Misafir sistemlerde ikinci adaptöre tablodaki adresi `/24` ile ver. Bu adaptörün ağ geçidi ve DNS alanlarını boş bırak. Gerekli paketleri kurduktan sonra NAT adaptörlerinin bağlantısını kes. Ağ kipleri için [VirtualBox kullanım kılavuzu](https://download.virtualbox.org/virtualbox/7.2.20/UserManual.pdf).
4. Wazuh merkezi üzerinde uygulanmış bir güvenlik duvarı varsa, host-only ağdan ajan verisi için TCP 1514 ve kayıt için TCP 1515'e, ana bilgisayardan dashboard için TCP 443'e izin ver.

## 2. Wazuh merkezi

`wazuh-manager` üzerinde Wazuh'un [güncel Quickstart kılavuzundaki](https://documentation.wazuh.com/current/quickstart.html) Ubuntu all-in-one kurulumunu kullan. Örnekteki kurallar Wazuh 4.14 ailesinin alanlarını kullanır.

```bash
curl -fSLO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

Yönetici parolasını güvenli bir yerde sakla. Kurulum arşivi ve parolalar laboratuvar dışında paylaşılmamalı. Ana bilgisayardan `https://192.168.56.10` adresine git ve sertifikanın laboratuvar yöneticisine ait olduğunu doğrula.

Bu deponun bir kopyasını yönetici VM'sine aktar. Depo kökünden, mevcut kural kimlikleriyle çakışma olmadığını kontrol edip özel kuralı yükle.

```bash
sudo install -o root -g wazuh -m 0640 config/wazuh/home-soc-lab.xml /var/ossec/etc/rules/home-soc-lab.xml
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
sudo systemctl is-active wazuh-manager
```

## 3. Windows ajanı ve Sysmon

1. Wazuh dashboard'da ajan dağıtım ekranını aç. Windows MSI'ı için oluşturulan komutta yönetici adresini `192.168.56.10`, ajan adını `win-endpoint` olarak kullan. [Windows ajanı kılavuzu](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-windows.html).
2. [Microsoft Sysinternals Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) paketini indir ve aç. `Sysmon64.exe` dosyasını bu deponun Windows VM'deki kopyasının köküne geçici olarak koy veya komutta dosyanın tam yolunu kullan. Yönetici PowerShell'iyle aşağıdaki komutları çalıştır. Sysmon zaten bu VM'ye kuruluysa önce mevcut ayarları sakla ve test yapılandırmasını yüklemek için `-i` yerine `-c` kullan.

```powershell
.\Sysmon64.exe -accepteula -i .\config\sysmon\process-create.xml
Get-WinEvent -ListLog 'Microsoft-Windows-Sysmon/Operational'
```

3. `C:\Program Files (x86)\ossec-agent\ossec.conf` dosyasında `<ossec_config>` içine [Windows toplama bloğunu](../config/wazuh/windows-localfile.xml) ekle. Kanal zaten listeleniyorsa mevcut girdiyi kullan.

```powershell
Restart-Service -Name WazuhSvc
Get-Service -Name WazuhSvc
Test-NetConnection 192.168.56.10 -Port 1514
```

## 4. Ubuntu ajanı ve auditd

1. Dashboard'daki Linux DEB ajan dağıtım komutunu aynı yönetici adresi ve `ubuntu-endpoint` ajan adıyla çalıştır. [Linux ajanı kılavuzu](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-linux.html).
2. Ubuntu uç noktasında depo kökünden audit özelliğini yükle. Bu kural, x64 uç noktada `/usr/bin/bash` için başarılı çalıştırmaları kaydeder.

```bash
sudo apt update
sudo apt install auditd
test "$(readlink -f /bin/bash)" = /usr/bin/bash
sudo install -o root -g root -m 0640 config/auditd/60-home-soc-lab.rules /etc/audit/rules.d/60-home-soc-lab.rules
sudo augenrules --load
sudo auditctl -l | grep -F soclab_bash
```

3. `/var/ossec/etc/ossec.conf` içinde `<ossec_config>` altına [Ubuntu toplama bloğunu](../config/wazuh/ubuntu-localfile.xml) ekle. Audit logu zaten aynı biçimde toplanıyorsa mevcut girdiyi kullan. [Wazuh auditd yapılandırması](https://documentation.wazuh.com/current/user-manual/capabilities/system-calls-monitoring/audit-configuration.html).

```bash
sudo systemctl enable --now wazuh-agent
sudo systemctl restart wazuh-agent
sudo systemctl is-active wazuh-agent
```

Dashboard'da her iki ajanın da **Active** olduğunu doğrula. Bağlantı sağlandıktan sonra NAT'ı kapat, her VM'nin temiz snapshot'ını al ve [doğrulama adımlarına](dogrulama.md) geç.
