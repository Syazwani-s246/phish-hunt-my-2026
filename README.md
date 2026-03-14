# QRaya: A Quishing Campaign Targeting TNG eWallet Users During Ramadhan 2026

> **VT Collection:** [QRaya - TNG eWallet Quishing Campaign MY 2026](https://www.virustotal.com/gui/collection/7d38c7c478078131663e9928cc5b5ac8f01c87a7ddb5882e9f8508c52ff5f8e8)

---

## Summary

During Ramadhan and Raya 2026, a quishing (QR code phishing) campaign was observed actively targeting Malaysian TNG eWallet users across Facebook and Telegram. Threat actors embedded malicious QR codes within posts designed to mimic the legitimate TNG Money Packet feature — a popular festive season tool for sharing eWallet credits. Victims who scan the QR codes are redirected to a convincing fake page that harvests their full name and Telegram phone number, likely for downstream fraud including SIM swap attacks or Telegram account takeover.

A secondary campaign, **Bantuan Aidilfitri RM750**, was also observed during the same period — distributing a fake government aid offer via Facebook and WhatsApp. The phishing page was hosted on Vercel (`register-now-7528.vercel.app`) and has since been taken down, likely due to Vercel's automated abuse detection. No further analysis was conducted as the infrastructure is no longer active. The rapid takedown contrasts with the primary TNG campaign, which remains live at time of writing — suggesting a more resilient and deliberate infrastructure setup by the threat actor.

---

## What is TNG Money Packet?

To understand the lure, context is important. TNG Money Packet is a legitimate feature that allows users to distribute eWallet credits to up to 100 recipients at once — in either Random or Equal distribution modes. During festive seasons, Money Packet QR codes go viral as users share them publicly for friends and family to scan and receive credits. This behaviour is widely normalised, making it an ideal social engineering vector.

---

## Analysis

### Lure & Social Engineering

Threat actors posted fake TNG Money Packet QR codes in Facebook groups with TNG-related themes and on Telegram channels, using highly emotive, religiously-charged language to lower victims' guard:

- *"Scan QR ni dapat RM300, doakan saya kaya"*
- *"Saya nak sedekah sikit kerana Allah Taala"*
- *"Harini nak belanja buka puasa, boleh scan QR"*
- *"Kongsi rezeki"*

This technique exploits the Islamic values of **sedekah** (charity) and **rezeki** (blessings) — framing the act of scanning as a virtuous, selfless deed. Victims are not just tricked by a fake offer; they are manipulated into believing they are receiving an act of generosity during a spiritually significant time. The threat actor deliberately targets the **emotional and religious state** of victims during Ramadhan.

Most Facebook posts have since been taken down, however the phishing infrastructure remains live — suggesting the threat actor may redeploy with new posts.

### Delivery

QR codes were embedded in images designed to visually mimic the legitimate TNG Money Packet UI — using TNG's blue colour scheme and familiar interface elements. The use of QR codes as a delivery mechanism is deliberate:

- Unlike hyperlinks, QR codes **cannot be hovered** to preview the destination URL
- Victims scan reflexively, especially in a festive context where scanning Money Packet QRs is normalised behaviour
- Multiple unique QR codes were observed across distribution channels, suggesting **per-campaign URL tracking** or resilience against single-URL takedown

### Infrastructure

Upon decoding the QR codes, multiple infrastructure clusters were identified:

**Cluster 1 — `t.ly` shortener → Fake TNG OAuth path**  
URLs constructed to mimic a legitimate TNG OAuth endpoint, using Indonesian-language path segments (`berbagirezki` = "sharing blessings", `bulansuciramadhan` = "holy month of Ramadhan"). This suggests the threat actor may be of Indonesian origin or is reusing Indonesian-language phishing kit infrastructure.

**Cluster 2 — Direct phishing domains**  
Domains registered specifically for this campaign:
- `myportalregistration.com/claim-segera`
- `tngduitraya.gbdjw.my`

**Cluster 3 — Fake TNG CDN domain**  
`cdntng.sit-e.com` — typosquatting the legitimate TNG CDN domain (`cdn.tngdigital.com.my`). Appended with an unusually long URL containing fake tracking parameters designed to simulate legitimate analytics traffic and appear credible to technically-aware victims.

**Cluster 4 — Malay-language targeting**  
`bantuan-tng.inst-my.online` — domain constructed with Malay keywords to target local victims.

### The Phishing Page

The landing page (`cdn-tngdigital9.my-regist.com`) demonstrates high visual fidelity:

- Accurate TNG blue colour scheme and branding
- Alipay+ logo (TNG's legitimate parent platform)
- "Share and Earn Money Pocket" and "Claim RM 300 MP" CTAs
- Domain typosquats the real TNG CDN: `cdn-tngdigital9.my-regist.com` vs `cdn.tngdigital.com.my`

Victims who click through are presented with a **PII harvesting form** requesting:
- Full name as per IC (MyKad)
- Active Telegram phone number

The form is reinforced with **fabricated social proof** — fake entries showing Malaysian names with statuses such as "Sukses" and "Diproses" — to simulate an active, credible programme.

The bottom of the page displays **stolen logos** from trusted Malaysian institutions: Bank Negara Malaysia, Kerajaan Malaysia, Lembaga Lebuhraya Malaysia, TNG eWallet, Sumbangan Asas Rahmah, MyKasih Foundation, and eMadani — a deliberate **authority spoofing** technique designed to overwhelm any remaining scepticism.

TNG eWallet has acknowledged QR code phishing activity via their official social media channels, however the identified infrastructure remains active at time of writing.

The relatively modest lure amount of RM300 further enhances believability — not so large as to trigger suspicion, yet meaningful enough to motivate action.

---

## Exploitation Requirements

This attack requires **full victim interaction** — it is not automated and involves no drive-by downloads or technical exploits. The threat actor relies entirely on the victim willingly submitting their information. The attack chain is:

1. Victim encounters QR code post in trusted Facebook group or Telegram channel
2. Victim scans QR code
3. Victim is redirected to convincing fake TNG page
4. Victim submits full name (IC) and Telegram number
5. Threat actor harvests PII for downstream abuse

---

## Impact

Harvested PII (full name + Telegram number) enables several downstream attacks:

- **SIM swap fraud** — attacker uses IC name + phone number to impersonate victim with telco
- **Telegram account takeover** — attacker requests OTP to hijack victim's Telegram account
- **Account takeover chain** — Telegram account used to access linked services or conduct further social engineering against victim's contacts
- **Data sale** — harvested PII sold on underground markets

---

## Affected Targets

- Malaysian TNG eWallet users, particularly active during festive seasons
- Members of TNG-related Facebook groups and Telegram channels
- Older users and those less familiar with URL verification
- Victims in financial need who are more susceptible to monetary lures during Raya

---

## TTPs (MITRE ATT&CK)

| Tactic | Technique | Description |
|---|---|---|
| Initial Access | T1566.002 — Spearphishing Link | QR code as delivery mechanism redirecting to phishing page |
| Initial Access | T1566 — Phishing | Social engineering via religious/emotional manipulation |
| Credential Access | T1056.003 — Web Portal Capture | PII harvested via fake web form |
| Exfiltration | T1041 — Exfiltration Over C2 Channel | Collected PII sent to attacker backend |

---

## IOCs

Full defanged IOC list: [`iocs.txt`](./iocs.txt)  
VT Collection: [QRaya - TNG eWallet Quishing Campaign MY 2026](https://www.virustotal.com/gui/collection/7d38c7c478078131663e9928cc5b5ac8f01c87a7ddb5882e9f8508c52ff5f8e8)

| IOC | Type | Cluster | Notes |
|---|---|---|---|
| `hxxps://t[.]ly/cdn.tngdigital[.]com[.]my/s/oauth2/berbagirezki/...` | URL | Cluster 1 | Fake TNG OAuth path, Indonesian-language strings |
| `hxxps://myportalregistration[.]com/claim-segera` | URL | Cluster 2 | Direct phishing domain |
| `hxxps://tngduitraya[.]gbdjw[.]my/` | URL | Cluster 2 | Direct phishing domain |
| `hxxps://t[.]ly/Claim11-money-pocket[.]com?r=qr` | URL | Cluster 2 | t.ly shortener to phishing domain |
| `hxxps://cdntng[.]sit-e[.]com/daftar/` | URL | Cluster 3 | Typosquats TNG CDN domain |
| `hxxps://bantuan-tng[.]inst-my[.]online/in` | URL | Cluster 4 | Malay-language targeting |
| `cdn-tngdigital9[.]my-regist[.]com` | Domain | Landing page | Typosquats cdn.tngdigital.com.my |
| `hxxps://shrturl[.]dev` | URL | Infrastructure | Fortinet flagged: Phishing |
| `hxxps://cq7zc1x[.]clxz-hv[.]xyz` | URL | Infrastructure | Cloudflare-protected credential harvester, ~3mo old domain |

---

## Mitigation

- **Never scan QR codes from unverified sources** — especially in public Facebook groups or forwarded Telegram messages, even during festive seasons
- **TNG eWallet does not ask for your IC name or Telegram number** via any web form — any page requesting this is fraudulent
- **Verify domains before submitting any information** — legitimate TNG domains end in `tngdigital.com.my`, not `.my-regist.com` or `.online`
- **Check for HTTPS is not enough** — phishing sites also use HTTPS. Always verify the full domain
- **Scan Money Packet QR codes only from people you personally know and trust**
- **Report suspicious links** to MyCERT: cyber999@cybersecurity.my or 1-300-88-2999

---

## Reporting

- MyCERT (Cyber999): cyber999@cybersecurity.my
- Google Safe Browsing: https://safebrowsing.google.com/safebrowsing/report_phish/
- VirusTotal Collection: [QRaya Campaign IOCs](https://www.virustotal.com/gui/collection/7d38c7c478078131663e9928cc5b5ac8f01c87a7ddb5882e9f8508c52ff5f8e8)

---

## References

- MITRE ATT&CK: https://attack.mitre.org/
- TNG Money Packet feature: https://www.touchngo.com.my/consumer/ewallet-features/money-packet/
- SAYS.com (Feb 2026): https://says.com/my/news/new-scam-leaves-ang-pow-with-rm5-at-homes-and-a-qr-code
- TNG eWallet official warning (Mar 2026): https://www.instagram.com/reel/DVYTHq2Eqkk/

---

*Submitted as part of Phish Hunt MY 2026 competition.*