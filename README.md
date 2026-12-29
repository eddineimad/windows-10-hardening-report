# 🔐 Audit & durcissement réseau d'un poste Windows 10 — retour d'expérience

> **Rapport technique anonymisé** — décembre 2026  
> Toutes les adresses IP, noms de machine, adresses MAC, noms de compte et chemins personnels ont été volontairement retirés. Les valeurs sensibles sont remplacées par des placeholders (`<TARGET_IP>`, `<LAN_CIDR>`).

---

## 🎯 En bref

| | Avant | Après |
|---|---|---|
| Ports TCP exposés | **15** | **13** |
| Intel AMT (623 / 16992) | ouvert | **fermé (filtré)** |
| Signature SMB | activée mais non requise | **obligatoire** |
| SMBv1 | désactivé | désactivé |
| Ports UDP ouverts | 0 | 0 |
| CVE confirmée | aucune | aucune |

**Contexte :** poste fixe personnel sous **Windows 10 Pro 22H2 (build 19045)**, réseau domestique, profil réseau **Public**, usage quotidien + labo (VMware Workstation, Cisco Packet Tracer). Objectif : réduire la surface d'exposition sans migrer vers Windows 11.

---

## 1. Cadre et périmètre

- Cible : **ma propre machine**, sur mon réseau personnel.
- Aucun test intrusif sur les autres appareils du LAN (uniquement une découverte réseau : ping sweep + table ARP).
- Scan **non authentifié** (pas de credentials fournis à Nmap), aucune exploitation, aucun déni de service.
- Les seuls identifiants présents dans cet article sont des ports et des versions de logiciels — aucune donnée personnelle.

---

## 2. Outils utilisés

- **Nmap 7.993** dans un conteneur Docker (`--network host`), scripts NSE ciblés (`smb-vuln-*`, `smb2-security-mode`, `smb-protocols`, `ssl-*`, `http-vuln-cve2017-5689`, catégorie `vuln`).
- **PowerShell 5.1** : `Get-NetTCPConnection`, `Get-NetUDPEndpoint`, `Get-NetNeighbor`, `Get-SmbServerConfiguration`, `Set-SmbServerConfiguration`, `New-NetFirewallRule`, `Get-MpComputerStatus`.
- **Shannon** (orchestrateur de tests de sécurité) pour piloter le conteneur et Nmap.
- Pas de scanner authentifié type Nessus/OpenVAS : les résultats sont ceux de tests réseau non authentifiés.

---

## 3. Méthodologie

1. **Reconnaissance** : découverte des hôtes du LAN, inventaire des sockets en écoute côté poste.
2. **Scan réseau** : TCP complet (`-p-`), UDP (top 100/200), détection de versions et scripts NSE ciblés.
3. **Analyse** : distinction entre *vulnérabilité confirmée* et *surface d'exposition*.
4. **Durcissement** : trois mesures ciblées, réversibles, avec commandes de rollback.
5. **Validation** : re-scan complet et comparaison avant/après.

---

## 4. État initial (avant durcissement)

### Ports TCP exposés : 15

| Port | Service | Processus | Remarque |
|---|---|---|---|
| 135 | Windows RPC | svchost | normal |
| 139 | NetBIOS-SSN | System | normal |
| 445 | SMB | System | signature non requise |
| 623, 16992 | **Intel AMT** (HTTP) | LMS.exe | surface de gestion distante |
| 902, 912 | **VMware auth** | vmware-authd | exposé sur toutes interfaces |
| 5040 | Connected Devices Platform | svchost | normal |
| 7680 | Delivery Optimization | svchost | normal |
| 49664–49670 | RPC dynamiques | lsass, services, etc. | normal |

- Ports **filtrés** : 38000/39000 (Packet Tracer arrêté), 49669 (écoute seulement en local).
- **UDP** : 100 % des ports testés filtrés (pare-feu efficace).
- Déjà en place : pare-feu Windows actif sur les 3 profils (inbound = Block), Defender temps réel et signatures à jour, SMBv1 désactivé, MS17-010 non vulnérable, PUA activé, ASR en mode audit.

### Surfaces d'exposition retenues

| Constat | Niveau | Détail |
|---|---|---|
| Signature SMB non requise | Faible / Moyen (LAN) | risque de downgrade / MITM SMB sur le réseau local |
| Intel AMT 11.8.97.4739 exposé (623/16992) | Faible | accès web désactivé, CVE-2017-5689 non vulnérable sur cette version |
| VMware authd (902/912) exposé | Faible | service de gestion des VM joignable depuis le LAN |
| Windows 10 22H2 hors support | Moyen (contexte) | fin de support 14/10/2025, ESU grand public clos le 13/10/2026 |

> Aucune CVE critique ou élevée confirmée par Nmap. Aucun port ni service inattendu.

---

## 5. Durcissement appliqué

### 5.1 Signature SMB obligatoire

```powershell
# Avant : EnableSecuritySignature=False, RequireSecuritySignature=False
Set-SmbServerConfiguration -EnableSecuritySignature $true -RequireSecuritySignature $true -Force
# Rollback :
# Set-SmbServerConfiguration -EnableSecuritySignature $false -RequireSecuritySignature $false -Force
```

### 5.2 Désactivation d'Intel AMT côté Windows (service LMS)

```powershell
Stop-Service LMS -Force
Set-Service LMS -StartupType Disabled
# Rollback :
# Set-Service LMS -StartupType Automatic; Start-Service LMS
```

Résultat : plus aucun socket en écoute sur 623/16992, aucun redémarrage requis.

### 5.3 Blocage pare-feu entrant de VMware auth (TCP 902/912)

```powershell
New-NetFirewallRule `
  -DisplayName "Hardening - Block VMware auth (902/912) inbound" `
  -Direction Inbound -Action Block -Protocol TCP -LocalPort 902,912 `
  -Profile Any -Enabled True
# Rollback :
# Remove-NetFirewallRule -DisplayName "Hardening - Block VMware auth (902/912) inbound"
```

Le service `VMAuthdService` reste lancé (VMware Workstation en a besoin pour démarrer des VM) ; seule l'exposition réseau est bloquée par une règle Block explicite, prioritaire sur les règles d'autorisation.

**Non réalisé volontairement :** mise à niveau vers Windows 11 (choix de l'utilisateur), désactivation de `VMAuthdService` (optionnel), désactivation d'AMT au niveau BIOS/firmware (nécessite un redémarrage).

---

## 6. Validation après durcissement (re-scan)

| Vérification | Résultat |
|---|---|
| Ports TCP exposés | **13** (contre 15) — 623 et 16992 ont disparu |
| 623 / 16992 | **filtered** ✅ |
| `smb2-security-mode` | **`Message signing enabled and required`** ✅ |
| SMBv1 | absent — dialectes 2.0.2 → 3.1.1 ✅ |
| MS17-010 | non vulnérable ✅ |
| UDP (top 100) | aucun port ouvert ✅ |
| NSE `vuln` (hors faux positifs) | aucune CVE confirmée ✅ |
| Defender / pare-feu | temps réel actif, signatures à jour, 3 profils en Block ✅ |

### Pourquoi 902/912 restent « open » depuis le conteneur

La règle de blocage est bien en place, mais **le trafic du conteneur Docker en `--network host` vers l'IP de l'hôte arrive comme une auto-connexion** (`<TARGET_IP>:902 ← <TARGET_IP>:éphémère`), que Windows ne filtre jamais par pare-feu. Depuis une **autre machine du LAN**, la règle Block s'applique. Ce point n'a pas pu être testé depuis un second hôte (seuls le routeur et des appareils tiers non autorisés étaient présents).

---

## 7. Ce que j'en retire (pièges et leçons)

1. **`nmap -p-` avec peu de retransmissions peut rater des ports.** Mes deux scans complets ne voyaient pas les mêmes ports dynamiques ; le scan ciblé `-sV -sC` et la table `Get-NetTCPConnection` font foi. Toujours croiser réseau et hôte.
2. **Un conteneur `--network host` sur la même machine contourne le pare-feu Windows** (auto-connexion). Ne jamais valider une règle de blocage entrante depuis un conteneur local.
3. **Service exposé ≠ vulnérabilité.** Intel AMT était exposé mais son accès web était désactivé et sa version (11.8.97.4739) n'était pas vulnérable à CVE-2017-5689. On réduit d'abord la surface, on ne crie pas au loup.
4. **Le durcissement ne remplace pas le patch management.** Windows 10 22H2 n'est plus supporté : sans migration, le risque résiduel reste entier même avec une configuration parfaite.
5. **La signature SMB se vérifie des deux côtés** : `Get-SmbServerConfiguration` sur l'hôte et `smb2-security-mode` depuis le réseau. Avant, Nmap voyait « enabled but not required » ; après, « enabled and required ».
6. **Découverte réseau :** le ping sweep depuis le conteneur marquait les 254 adresses « up » (proxy ARP/NAT) — inutilisable. Le sweep Windows + table ARP est fiable.

---

## 8. Risque résiduel et suite

- **Windows 10 EOL** : plus de correctifs officiels ; options sans Windows 11 : hygiène stricte (Defender, navigateurs à jour, profil Public), micro-correctifs tiers payants (type 0patch, non installé), ou migration planifiée plus tard.
- **VMware 902/912** : bloqué au LAN mais toujours en écoute ; désactiver `VMAuthdService` si VMware Workstation inutilisé.
- **Intel AMT** : service Windows désactivé ; vérifier AMT dans le BIOS si le vPro n'est pas utilisé.
- **Prochains pas** : scan authentifié et périodique (mensuel), revue des journaux de sécurité.

---

## 9. Commandes prêtes à l'emploi (adaptées à votre environnement)

```powershell
# Sur l'hôte — signature SMB obligatoire
Set-SmbServerConfiguration -EnableSecuritySignature $true -RequireSecuritySignature $true -Force

# Désactiver Intel AMT côté Windows (si vPro inutilisé)
Stop-Service LMS -Force; Set-Service LMS -StartupType Disabled

# Bloquer VMware auth (902/912) depuis le réseau (service conservé pour l'usage local)
New-NetFirewallRule -DisplayName "Block VMware auth (902/912) inbound" `
  -Direction Inbound -Action Block -Protocol TCP -LocalPort 902,912 -Profile Any -Enabled True

# Vérifications post-durcissement
Get-SmbServerConfiguration | Select-Object EnableSecuritySignature, RequireSecuritySignature
Get-NetTCPConnection -State Listen | Where-Object { $_.LocalPort -in 623,16992,902,912 } | Select-Object LocalAddress, LocalPort, OwningProcess

# Depuis une machine de test autorisée
nmap -Pn -sV -p 135,139,445,623,902,912,16992 --script "smb2-security-mode,smb-vuln-ms17-010" <TARGET_IP>
```

---

*Rapport rédigé à partir des sorties réelles de Nmap et de PowerShell. Les données d'identification (IP, hôte, MAC, compte) ont été retirées pour publication.*
