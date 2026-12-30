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

W widoku **Threat Hunting -> Events** dla hosta `ubuntuu` pojawiły się zdarzenia z przebiegu ataku:

* Reguły `5760` oraz `5503`: nieudane próby logowania SSH
* Reguła `5715`: udane logowanie w trakcie tej samej serii prób
* Reguły `5501` oraz `5502`: otwarcie i zamknięcie sesji

![Wykryte logi SSH w Wazuh SIEM](/assets/img/dolstrony.png)

## Ocena alertu (triage)

Najważniejsze zdarzenie w tej serii ma niski poziom. Reguła `5715` (udane logowanie) ma poziom **3**, a nieudane próby poziom **5**, więc przy sortowaniu według ważności łatwo ją przeoczyć. To ona pokazuje jednak, że atak się powiódł. Potwierdza to wynik Hydry: słabe hasło konta `vboxuser` zostało odgadnięte.

| Pytanie | Odpowiedź |
| :--- | :--- |
| Co się stało? | Seria nieudanych logowań SSH i jedno udane w ciągu kilku sekund |
| Jakie konto? | `vboxuser` |
| Czy atak się powiódł? | Tak: reguła `5715` i otwarta sesja (`5501`) |
| Klasyfikacja | **True Positive**, przejęte konto |
| Dalszy krok | Eskalacja do SOC L2 / zespołu reagowania na incydenty |

### Dlaczego nie pojawił się alert o brute-force?

Wazuh ma do tego osobną regułę `5763` (poziom **10**). Uruchamia się ona dopiero po **8** zdarzeniach `5760` z tego samego adresu IP w ciągu **120 sekund**. Lista `hasla.txt` zawierała tylko 5 haseł, z czego 4 były błędne, więc próg nie został osiągnięty.

Wniosek: brak alertu o wysokim poziomie nie oznacza braku ataku. Krótka lista dobrze dobranych haseł może zmieścić się poniżej progu, dlatego warto szukać także udanych logowań poprzedzonych błędami lub występujących tuż obok nich.

### Mapowanie na MITRE ATT&CK

| Technika | Nazwa | Gdzie widoczna |
| :--- | :--- | :--- |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001/) | Brute Force: Password Guessing | reguły `5760`, `5503` |
| [T1021.004](https://attack.mitre.org/techniques/T1021/004/) | Remote Services: SSH | reguła `5760` |
| [T1078](https://attack.mitre.org/techniques/T1078/) | Valid Accounts | reguły `5715`, `5501` |

## Reakcja na incydent

W laboratorium atak był kontrolowany. W środowisku produkcyjnym kolejne kroki wyglądałyby tak:

1. **Ograniczenie:** odizolowanie hosta od sieci i zablokowanie adresu IP atakującego.
2. **Konto:** zablokowanie `vboxuser`, zakończenie aktywnych sesji i zmiana hasła, także wszędzie tam, gdzie było używane ponownie.
3. **Sprawdzenie działań po zalogowaniu:** historia logowań, polecenia `sudo`, nowe konta, zadania cron i klucze SSH.
4. **Zakres:** wyszukanie w SIEM tego samego adresu IP i konta na innych hostach.
5. **Dokumentacja:** oś czasu, wskaźniki (IP, konto, reguły) i podjęte działania w zgłoszeniu.

Przydatne polecenia na hoście z Ubuntu:

```bash
# Udane i nieudane logowania SSH
sudo grep -E "Accepted|Failed password" /var/log/auth.log

# Ostatnie sesje i aktualnie zalogowani użytkownicy
last -a | head
who

# Klucze SSH i zadania cron konta vboxuser
sudo cat /home/vboxuser/.ssh/authorized_keys
sudo crontab -l -u vboxuser
```

## Wnioski i zabezpieczenie

Aby ograniczyć ryzyko takiego ataku na serwerze SSH, warto:

1. Wyłączyć logowanie hasłem (`PasswordAuthentication no` w `/etc/ssh/sshd_config`) i używać kluczy SSH.
2. Włączyć usługę **Fail2Ban**, która blokuje adres IP po powtarzających się nieudanych próbach logowania.
3. Ustawić silne, unikalne hasła i ograniczyć dostęp do portu `22` do zaufanych adresów IP.

## Co dalej

* Powtórzyć atak z listą co najmniej 10 haseł i sprawdzić, czy pojawi się reguła `5763`.
* Włączyć Fail2Ban i porównać przebieg ataku przed zmianą i po niej.
