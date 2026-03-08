# Splunk Threat Hunting: Malware C2 Beaconing Detection
*Turkish translation is available below / Türkçe çevirisi aşağıdadır.*

## 🇬🇧 English - Objective
The objective of this lab is to perform advanced Threat Hunting on proxy/network traffic to detect hidden Malware Command and Control (C2) communications. Instead of relying on static Indicators of Compromise (IOCs), I utilized behavioral analysis and statistical anomalies to identify automated beaconing activity within a noisy network environment.

### Tools & Environment
* **SIEM:** Splunk Enterprise
* **Log Source:** Custom Simulated Proxy/Network Logs
* **Threat Analyzed:** Malware C2 Beaconing (Heartbeat)

### Step 1: Statistical Anomaly Detection & Regex (SPL)
To find the hidden C2 server without knowing its IP or domain, I wrote an advanced SPL query using Regular Expressions (`rex`) to dynamically extract all HTTP outbound requests. I then applied statistical commands (`stats count`) to sort and identify abnormal frequency patterns. 
* **Hunting Query:** `index="network" | rex field=_raw "(?<Hedef_URL>http[^\s]+)" | stats count by Hedef_URL | sort - count`

This behavioral approach immediately highlighted the malicious domain (`update-server-sys.xyz`) which had an unnaturally high frequency of automated connections compared to normal user web browsing.

<img src="1-c2-beaconing.png">

### Step 2: C2 Alert Configuration
Once the malicious C2 domain was identified, I engineered a high-severity alert to automatically trigger upon any future connections to this infrastructure, allowing the SOC team to quarantine infected endpoints immediately.
* **Target Indicator:** `update-server-sys.xyz`
* **Alert Title:** CRITICAL: Malware C2 Beaconing Activity Detected

<img src="2-c2-alert.png">

## Conclusion
This project demonstrates proficiency in proactive Threat Hunting, utilizing SPL Regular Expressions (Regex) and frequency analysis to detect unknown threats based on behavioral anomalies rather than known signatures.

---

## 🇹🇷 Türkçe - Amacımız
Bu laboratuvarın amacı, ağ ve proxy trafiği üzerinde gelişmiş Tehdit Avcılığı (Threat Hunting) yaparak gizli Zararlı Yazılım Komuta Kontrol (C2) iletişimlerini tespit etmektir. Statik IOC'lere (Uzlaşma Göstergeleri) bel bağlamak yerine, gürültülü bir ağ ortamında otomatik beaconing (sinyal/kalp atışı) trafiğini yakalamak için davranışsal analiz ve istatistiksel anormalliklerden faydalandım.

### Araçlar ve Ortam
* **SIEM:** Splunk Enterprise
* **Log Kaynağı:** Özel Simüle Edilmiş Ağ/Proxy Logları
* **İncelenen Tehdit:** Malware C2 Beaconing 

### 1. Aşama: İstatistiksel Anormallik Tespiti ve Regex (SPL)
C2 sunucusunu IP veya domain (alan adı) bilgisi olmadan bulabilmek için, Regex (`rex`) kullanarak dışarıya giden tüm HTTP isteklerini dinamik olarak çıkaran gelişmiş bir SPL sorgusu yazdım. Ardından, anormal frekans kalıplarını belirleyip sıralamak için istatistiksel komutlar (`stats count`) uyguladım.
* **Avlanma Sorgusu:** `index="network" | rex field=_raw "(?<Hedef_URL>http[^\s]+)" | stats count by Hedef_URL | sort - count`

Bu davranışsal yaklaşım, normal bir kullanıcının web gezintisine kıyasla doğal olmayan, çok yüksek frekansta otomatik bağlantı kuran zararlı domain'i (`update-server-sys.xyz`) anında ortaya çıkardı.

<img src="1-c2-beaconing.png">

### 2. Aşama: C2 Alarm Konfigürasyonu
Zararlı C2 domain'i tespit edildikten sonra, bu altyapıya gelecekte yapılacak herhangi bir bağlantıda otomatik olarak tetiklenecek "High-Severity" (Yüksek Kritiklik) seviyesinde bir alarm tasarladım. Bu sayede SOC ekibi, enfekte olmuş uç noktaları (endpoint) anında karantinaya alabilecektir.
* **Hedef Gösterge (IOC):** `update-server-sys.xyz`
* **Alarm Başlığı:** CRITICAL: Malware C2 Beaconing Activity Detected

<img src="2-c2-alert.png">

## Sonuç
Bu proje, bilinen imzalara (signature) göre değil davranışsal anormalliklere odaklanarak bilinmeyen tehditleri tespit etme sürecini gösteriyor. SPL, Regex ve frekans analizi kullanarak proaktif Tehdit Avcılığı konusundaki yetkinliği pratik bir şekilde kanıtlıyor.
