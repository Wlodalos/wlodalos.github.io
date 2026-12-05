---
title: "Ściągawka SOC L1: Windows Event ID oraz filtry Wireshark"
date: 2026-12-04 18:00:00 +0100
categories: [Notes & Cheat Sheets, Blue Team]
tags: [soc, windows-events, wireshark, network, logs, blue-team]
---

Zestawienie podstawowych identyfikatorów zdarzeń **Windows Security / System** oraz filtrów wyświetlania w **Wiresharku**, przydatnych podczas triage alertów, analizy logów i badania incydentów na poziomie **SOC Level 1**.

## Windows Event ID – kluczowe zdarzenia dla SOC L1

### Uwierzytelnianie i konta użytkowników

* **4624 – Udane logowanie (An account was successfully logged on):** sprawdź pole *Logon Type* (np. `2` = interaktywne przy konsoli, `3` = sieciowe np. SMB/udziały, `10` = RDP) oraz *Source Network Address* / *Workstation Name*.
* **4625 – Nieudane logowanie (An account failed to log on):** duża liczba takich zdarzeń z jednego adresu IP lub na wiele kont wskazuje na *Brute-Force* lub *Password Spraying*. Zwróć uwagę na *Status* / *Sub Status* (np. nieznane hasło, zablokowane konto).
* **4720 – Utworzono konto użytkownika:** weryfikuj, czy nowe konto powstało zgodnie ze zgłoszeniem (np. w Active Directory lub lokalnie), szczególnie jeśli wkrótce potem dodano je do grup uprzywilejowanych.
* **4732 / 4728 – Dodano członka do grupy lokalnej / globalnej:** bardzo istotne przy wykrywaniu eskalacji uprawnień (np. dopisanie konta do grupy *Administrators* lub *Domain Admins*).

### Procesy, usługi i integralność logów

* **4688 – Utworzono nowy proces (A new process has been created):** wymaga włączonego audytu tworzenia procesów (oraz najlepiej pełnej linii poleceń). Pomaga wyłapać podejrzane uruchomienia np. `powershell.exe`, `cmd.exe`, `mshta.exe`, `rundll32.exe` czy `certutil.exe`.
* **7045 – Zainstalowano nową usługę w systemie (log *System*):** napastnicy często rejestrują usługę wskazującą na złośliwy plik wykonywalny lub skrypt, aby uzyskać trwałość (*Persistence*) albo wykonać kod na zdalnym hoście.
* **1102 – Wyczyszczono dziennik zdarzeń zabezpieczeń (The audit log was cleared):** wysoki priorytet – próba zatarcia śladów po działaniach w systemie.

### Szybka checklista przy analizie logów Windows

1. **Kto i skąd?** Sprawdź *Account Name*, *TargetUserName* oraz źródłowy adres IP lub nazwę hosta.
2. **Kiedy i jak często?** Porównaj czas zdarzeń (*TimeCreated*) oraz sprawdź, czy to pojedynczy incydent czy seria powtórzeń w krótkim oknie czasowym.
3. **Czy to typowe dla środowiska?** Zweryfikuj, czy dany host, konto serwisowe lub narzędzie administracyjne nie generuje takiego ruchu na co dzień.

---

## Wireshark – przydatne filtry wyświetlania

### Adresy, porty i protokoły

* `ip.addr == 192.168.56.10` – cały ruch (wysyłany i odbierany) z lub do wskazanego adresu IP.
* `ip.src == 192.168.56.101 && ip.dst == 192.168.56.10` – ruch kierunkowy od konkretnego źródła do konkretnego celu.
* `tcp.port == 445` – ruch na porcie `445` (np. SMB) w dowolnym kierunku; `tcp.dstport == 3389` zawęża do ruchu inicjowanego w stronę RDP.
* `dns` lub `http` lub `smb2` lub `arp` – szybkie zawężenie widoku do wybranego protokołu.

### Rekonesans, błędy i podejrzane zachowania

* `tcp.flags.syn == 1 && tcp.flags.ack == 0` – pakiety `SYN` bez `ACK` (częste przy skanowaniu portów np. Nmapem lub inicjowaniu wielu połączeń).
* `tcp.flags.reset == 1` – pakiety `RST` (zerwanie lub odrzucenie połączenia, np. zamknięty port lub przerwanie sesji).
* `dns.qry.name contains "example"` – wyszukiwanie zapytań DNS zawierających konkretny fragment domeny (np. przy analizie ruchu C2 lub podejrzanych domen).
* `http.request.method == "POST"` – żądania HTTP `POST` (warto sprawdzić m.in. przy analizie przesyłania danych lub formularzy).

### Wskazówka do pracy z pakietami

* Kliknij prawym przyciskiem na wybrane pole w oknie szczegółów pakietu (np. adres IP, port lub pole protokołu) i wybierz **Apply as Filter -> Selected**, aby szybko zbudować filtr bez literówek.
* Do prześledzenia całej rozmowy w ramach jednego połączenia użyj **Follow -> TCP Stream** (lub **UDP Stream**).
