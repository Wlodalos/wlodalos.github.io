---
title: "Wykrywanie skanowania portów Nmap w Wiresharku"
categories: [Home Lab, Blue Team]
tags: [nmap, wireshark, network, reconnaissance, kali, blue-team]
---

<!--
SZKIC: nie pojawia się na stronie, dopóki leży w folderze _drafts.

Przed publikacją:
1. Wykonaj ćwiczenie i uzupełnij wszystkie miejsca oznaczone UZUPEŁNIJ.
2. Zrzuty ekranu wgraj do assets/img/ i odkomentuj linie z obrazami.
3. Sprawdź, czy adresy IP zgadzają się z Twoim labem.
4. Przenieś plik do _posts/ jako RRRR-MM-DD-wykrywanie-skanowania-nmap-wireshark.md
   i dodaj w nagłówku pole date, np. date: 2027-01-10 18:00:00 +0100
-->

## Cel ćwiczenia

Celem ćwiczenia było wykonanie skanowania portów z maszyny Kali Linux i rozpoznanie go w ruchu sieciowym za pomocą Wiresharka.

## Środowisko testowe

* Maszyna skanująca: Kali Linux (`192.168.56.101`)
* Cel: Ubuntu (`192.168.56.102`)
* Wirtualizacja: Oracle VirtualBox

> Skanowanie wykonuj tylko na własnych systemach lub za zgodą ich właściciela.
{: .prompt-warning }

## Przebieg

Po uruchomieniu przechwytywania na interfejsie `eth0` wykonano dwa skanowania:

```bash
# Skanowanie SYN (wymaga uprawnień roota)
sudo nmap -sS -p 1-1000 192.168.56.102

# Skanowanie z pełnym połączeniem TCP
nmap -sT -p 1-1000 192.168.56.102
```

**UZUPEŁNIJ:** otwarte porty z wyniku Nmapa i czas skanowania.

<!-- ![Wynik skanowania Nmap](/assets/img/nmap-wynik.png) -->

## Analiza w Wiresharku

### 1. Próby połączenia

```text
ip.src == 192.168.56.101 && tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Na skanowanie wskazuje wiele pakietów `SYN` z jednego adresu do wielu różnych portów w krótkim czasie.

**UZUPEŁNIJ:** liczba pakietów (pasek stanu, pole *Displayed*) i przedział czasu.

<!-- ![Pakiety SYN w Wiresharku](/assets/img/nmap-syn.png) -->

### 2. Porty otwarte

```text
ip.src == 192.168.56.102 && tcp.flags.syn == 1 && tcp.flags.ack == 1
```

Odpowiedź `SYN, ACK` oznacza otwarty port.

**UZUPEŁNIJ:** porty, które odpowiedziały, i porównanie z wynikiem Nmapa.

### 3. Porty zamknięte

```text
ip.src == 192.168.56.102 && tcp.flags.reset == 1 && tcp.flags.ack == 1
```

Zamknięty port odpowiada pakietem `RST, ACK`. Brak odpowiedzi zwykle oznacza filtrowanie przez zaporę.

**UZUPEŁNIJ:** liczba odpowiedzi.

### 4. Różnica między `-sS` i `-sT`

| Skan | Otwarty port: przebieg | Pełne połączenie |
| :--- | :--- | :--- |
| `-sS` | `SYN` → `SYN, ACK` → `RST` | Nie |
| `-sT` | `SYN` → `SYN, ACK` → `ACK` → `RST, ACK` | Tak |

Skan `-sS` nie kończy uzgadniania połączenia, więc usługa na porcie zwykle nie zapisze go w swoich logach. W ruchu sieciowym nadal go widać.

**UZUPEŁNIJ:** zrzut jednego otwartego portu z obu skanów (filtr `tcp.port == 22`).

## Wnioski dla analityka SOC L1

* **MITRE ATT&CK:** [T1046](https://attack.mitre.org/techniques/T1046/) – Network Service Discovery.
* **Co sprawdzić:** czy adres źródłowy należy do autoryzowanego skanera podatności, ile hostów i portów objął skan oraz czy po nim nastąpiły próby logowania.
* **Kiedy eskalować:** gdy źródło jest nieznane albo po skanie widać połączenia z wykrytymi usługami.

**UZUPEŁNIJ:** własny wniosek z ćwiczenia.
