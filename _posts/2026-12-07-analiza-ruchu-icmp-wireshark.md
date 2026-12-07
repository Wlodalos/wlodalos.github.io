---
title: "Analiza ruchu ICMP (ping) w Wiresharku – perspektywa SOC L1"
date: 2026-12-07 19:00:00 +0100
categories: [Home Lab, Blue Team]
tags: [wireshark, icmp, ping, network, tcp-ip, blue-team]
---

## Cel ćwiczenia

Celem zadania było przechwycenie i przeanalizowanie ruchu sieciowego **ICMP** (`Echo request` / `Echo reply`) generowanego poleceniem `ping` pomiędzy maszyną **Kali Linux** (`192.168.56.101`) a **Ubuntu** (`192.168.56.102`) w środowisku wirtualnym (interfejs `eth0`), a następnie odczytanie nagłówków pakietu w **Wiresharku**.

## Przechwycenie i filtrowanie w Wiresharku

Po zatrzymaniu przechwytywania zastosowałem filtr wyświetlania:

```text
ip.addr == 192.168.56.102
```

Filtr zawęził widok wyłącznie do pakietów związanych z hostem docelowym `192.168.56.102`, pokazując naprzemienne żądania `Echo (ping) request` oraz odpowiedzi `Echo (ping) reply` (numery pakietów `23–30`, rosnące `seq=1/256` itd.).

![Lista przefiltrowanych pakietów ICMP w Wiresharku](/assets/img/wireshark-icmp-list.png)

## Analiza pakietu nr 23

Po kliknięciu pakietu nr `23` (`Echo (ping) request`) można prześledzić poszczególne warstwy sieciowe:

* **Ethernet II:** ruch z adresu MAC `08:00:27:9d:15:e7` (nadawca) do `08:00:27:94:46:23` (odbiorca).
* **Internet Protocol Version 4:** adres źródłowy `192.168.56.101`, adres docelowy `192.168.56.102`.
* **ICMP:** `Type: Echo (ping) request (8)`, `Code: 0`, poprawna suma kontrolna (`Checksum: 0x6b2a [correct]`) oraz odnośnik do odpowiedzi `[Response frame: 24]`.

![Szczegóły pakietu numer 23 w Wiresharku](/assets/img/wireshark-icmp-packet23.png)

## Wnioski dla analityka SOC L1

* **Weryfikacja łączności:** prawidłowa para `request` + `reply` z niskim opóźnieniem (ok. 8 ms) i `ttl=64` potwierdza, że hosty są aktywne i osiągalne w tej samej podsieci `192.168.56.0/24`.
* **Kiedy zwrócić uwagę na ruch ICMP:** pojedynczy test `ping` jest zjawiskiem rutynowym, natomiast gwałtowny skok liczby pakietów `Echo request` z jednego adresu IP w krótkim czasie może wskazywać na rekonesans sieci (skanowanie żywych hostów) lub nietypową aktywność w segmencie sieci.
* **Kontekst warstw:** połączenie adresu IP z adresem MAC w Wiresharku ułatwia szybkie powiązanie zdarzenia sieciowego z konkretnym interfejsem w sieci lokalnej.
