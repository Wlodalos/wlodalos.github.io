---
title: Projekty
icon: fas fa-flask
order: 4
mermaid: true
---

Projekty z mojego domowego laboratorium. Każdy opisuje przebieg ćwiczenia, zebrane dane i wnioski z perspektywy analityka SOC L1.

## Laboratorium

Środowisko działa w **Oracle VirtualBox**. Ataki wykonuję wyłącznie na własnych maszynach wirtualnych.

```mermaid
flowchart TB
  subgraph A["Ćwiczenie: SSH brute-force"]
    direction LR
    K1["Kali Linux<br/>Hydra"] -->|"SSH, port 22"| U1["Ubuntu 192.168.100.16<br/>serwer SSH + Wazuh"]
  end
  subgraph B["Ćwiczenie: analiza ICMP"]
    direction LR
    K2["Kali Linux 192.168.56.101<br/>Wireshark"] <-->|"Echo request / reply"| U2["Ubuntu<br/>192.168.56.102"]
  end
  A ~~~ B
```

## Zrealizowane

### Wykrywanie ataku SSH Brute-Force w Wazuh

Atak słownikowy Hydrą na serwer Ubuntu, analiza zdarzeń w SIEM, ocena alertu i plan reakcji.

* **Narzędzia:** Wazuh, Hydra, Kali Linux, Ubuntu
* **Umiejętności:** triage, analiza logów, MITRE ATT&CK, reagowanie na incydenty
* [Przeczytaj wpis]({% post_url 2026-12-02-wykrywanie-ssh-brute-force-wazuh %})

### Analiza ruchu ICMP w Wiresharku

Przechwycenie ruchu `ping` między dwiema maszynami i odczytanie nagłówków pakietu warstwa po warstwie.

* **Narzędzia:** Wireshark, Kali Linux, Ubuntu
* **Umiejętności:** analiza pakietów, filtry wyświetlania, model TCP/IP
* [Przeczytaj wpis]({% post_url 2026-12-07-analiza-ruchu-icmp-wireshark %})

## Materiały pomocnicze

* [Ściągawka SOC L1: Windows Event ID oraz filtry Wireshark]({% post_url 2026-12-05-windows-event-id-wireshark-soc-l1 %})

## W planach

* Wykrywanie skanowania portów Nmap w Wiresharku
* Ochrona SSH z Fail2Ban: porównanie ataku przed zmianą i po niej
