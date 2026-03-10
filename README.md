# 🎲 Dicee – Reactive State Management & Infrastructure Hardening

Ein modernes Flutter-Projekt zur Demonstration von reaktivem State Management und einer gehärteten Build-Infrastruktur.

## 🚀 Technische Highlights

Dieses Projekt geht über die Standard-Bootcamp-Lösungen hinaus und wurde nach professionellen Enterprise-Maßstäben optimiert:

- **Reaktives State Management:** Implementierung von `setState()` zur dynamischen Steuerung der UI-Zustände.
- **Infrastructure Hardening:** Migration auf **Gradle 8.7** und **Kotlin 2.1**, um maximale Build-Performance und Kompatibilität mit dem Android-Ökosystem von 2026 zu gewährleisten.
- **Clean Architecture Principles:** Strikte Trennung von Geschäftslogik (Würfel-Algorithmus) und UI-Widgets durch zentrale Funktionen (DRY-Prinzip).

## 🛠 Tech Stack

- **Framework:** Flutter (Latest Stable)
- **Language:** Dart
- **Build-System:** Gradle 8.7 (Wrapper)
- **Kotlin Integration:** Version 2.1
- **IDE:** Android Studio (Professional Workflow)

## 💡 Lessons Learned & Architecture

Während der Entwicklung wurde besonderer Wert auf die Wartbarkeit des Codes gelegt:
- **Zufallsgenerierung:** Mathematisch korrekte Transformation von 0-basierten Indizes auf 1-basierte Würfelwerte (`Random().nextInt(6) + 1`).
- **Synchronisation:** Effiziente Kopplung mehrerer UI-Elemente an eine zentrale Logik-Einheit zur Vermeidung von Code-Redundanz.

## 📈 Business Context

Dieses Repository dient als Nachweis für die Fähigkeit, bestehende App-Konzepte nicht nur funktional umzusetzen, sondern auch technisch zu härten ("Infrastructure Maintenance"). Ideal für Troubleshooting-Einsätze und MVP-Entwicklungen.

---
*Entwickelt mit Präzision und Fokus auf Systemstabilität.*
