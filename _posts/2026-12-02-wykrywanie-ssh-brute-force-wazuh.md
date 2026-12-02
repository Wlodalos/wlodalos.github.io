---
title: Wykrywanie ataku SSH Brute-Force w Wazuh SIEM
date: 2026-12-02 20:05:00 +0100
categories: [Home Lab, Blue Team]
tags: [wazuh, siem, ssh, brute-force, kali, linux]
---

## Cel projektu

Celem ćwiczenia było przeprowadzenie kontrolowanego ataku słownikowego na usługę SSH serwera Ubuntu z maszyny Kali Linux oraz sprawdzenie, jak zdarzenia zapisują się w Wazuh SIEM.

## Środowisko testowe

* Cel ataku i serwer SIEM: Ubuntu (`192.168.100.16`) z zainstalowanym Wazuh
* Maszyna atakująca: Kali Linux z narzędziem Hydra
* Wirtualizacja: Oracle VirtualBox

## Przebieg ataku

Po sprawdzeniu połączenia poleceniem `ping` przygotowano plik `hasla.txt` i uruchomiono atak słownikowy na konto `vboxuser`:

```bash
hydra -l vboxuser -P hasla.txt ssh://192.168.100.16
```

![Atak SSH Brute-Force w narzędziu Hydra](/assets/img/teminalHyrdra.png)

## Detekcja w Wazuh SIEM

W widoku **Threat Hunting -> Events** dla hosta `ubuntutu` pojawiły się zdarzenia z przebiegu ataku:

* Reguły `5760` oraz `5503`: nieudane próby logowania SSH
* Reguła `5715`: udane logowanie po wcześniejszych błędnych próbach
* Reguły `5501` oraz `5502`: otwarcie i zamknięcie sesji

![Wykryte logi SSH w Wazuh SIEM](/assets/img/dolstrony.png)

## Wnioski i zabezpieczenie

Aby ograniczyć ryzyko takiego ataku na serwerze SSH, warto:

1. Wyłączyć logowanie hasłem (`PasswordAuthentication no` w `/etc/ssh/sshd_config`) i używać kluczy SSH.
2. Włączyć usługę **Fail2Ban**, która blokuje adres IP po powtarzających się nieudanych próbach logowania.
