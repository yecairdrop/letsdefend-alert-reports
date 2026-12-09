# SOC Alarm İnceleme Raporlarım
*SOC Alert Investigation Reports — hands-on Tier 1 analyst practice writeups (LetsDefend)*

LetsDefend platformunda Tier 1 SOC analisti pratiği olarak incelediğim alarmların
raporları. Her rapor; alarmın özeti, izlediğim inceleme adımları, topladığım kanıtlar,
MITRE ATT&CK eşlemesi ve verdiğim TP/FP kararını gerekçesiyle içerir.

## Raporlar

| # | Alarm | Tür | Karar | Rapor |
|---|-------|-----|-------|-------|
| 1 | SOC141 - Phishing URL Detected | Phishing / Proxy | True Positive | [Rapor](raporlar/SOC141-phishing-url-detected.md) |

*(Tablo her yeni raporla güncellenir)*

## Kullandığım yöntem

1. **Oku** — alarmın kuralını ve ham veriyi anla
2. **Hipotez kur** — "bu gerçekse ne olmuş olmalı?"
3. **Kanıt topla** — log, EDR, header, hash/IP sorguları (VirusTotal, AbuseIPDB)
4. **Karar ver** — True Positive / False Positive, kanıta dayalı
5. **Raporla** — bir sonraki analistin benden devralabileceği netlikte

## Araçlar

LetsDefend (SIEM/Monitoring, Log Management, EDR, Case Management, Threat Intel,
Sandbox) · VirusTotal · AbuseIPDB · MXToolbox · Cisco Talos
