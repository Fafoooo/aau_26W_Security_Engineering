# Quellen – Lecture 10: Attacks on HW and Microarchitectures cont'd

## Verwendete Quelle

- **`SecEng10-2026.pdf`**, 47 PDF-Seiten, Titel „Lecture 10 – Attacks on HW and Microarchitectures cont'd“, DI Dr. Jasmin Wachter, „Based on R. Andersons Book + Slides“.
- Die Zuordnung **18.12.2026** stammt aus dem Moodle-Auftragskontext; der PDF-Erstellungszeitpunkt (18.12.2026, 11:01) liegt am selben Tag.
- Alle 47 Seiten wurden mit `pdftotext -layout` ausgelesen und zusätzlich als Bilder (110 dpi) kontrolliert, weil Diagramme, Codeblöcke und Sprechblasen teils nur im Bild stehen (S. 4, 8, 17, 24, 32, 35, 36, 41, 42, 44).
- **Alle Seitenverweise sind PDF-Seiten**, keine eingebetteten Abbildungsnummern.

## Zuordnung der Lernblöcke

- S. 1–3: Titel, Thema, Agenda (Meltdown, Spectre, HW-Abwehr, Prime+Probe).
- S. 4–5: Set-associatives Cache-Mapping, Adressbits tag/index/offset, LRU, gleicher Index → gleiches Set, Cache als geteilte Ressource.
- S. 6–7: Prime+Probe in vier Schritten, Begründung des Leaks, Treffer-/Fehlzugriffszeiten ~5 ns gegen ~100 ns.
- S. 8–10: AES-S-Box als Angriffsziel, Voraussetzungen, Mitigationen (Konstantzeit, HW-AES, Compiler-Barrier, Memory Fencing).
- S. 11–14: Speculative Execution und die fünf Stufen der CPU-Optimierung (Branch Predictor, BTB, Fetch/Decode, Reorder Buffer, Commit).
- S. 15–20: Meltdown-Ablauf, Codebeispiel, Zusammentwirken mit Prime+Probe, Konsequenzen, KPTI.
- S. 21–27: Spectre, v1/v2-Tabelle, Ablauf am Branch Predictor, Abgrenzung zu Meltdown.
- S. 28, 43: Schlussfolgerungen.
- S. 29–35: HW-Sicherheitsfunktionen, Übersicht, TPM-Aufbau, Schlüsseleigenschaften, EK-Zertifikat, Measured Boot.
- S. 36–37: Bedrohungsmodelle TPM gegen Enclave, Enclave-Varianten Trustzone/SGX/SEV.
- S. 38–42: TEE-Probleme: Seitenkanäle, SEV-Attestierungsbetrug, Firmware-Downgrade, Plundervolt.
- S. 44–46: Fragenfolien (relevant für den letzten Minitest), S. 47: Literatur.
- Die zehn Selbsttestfragen sind aus S. 45–46 abgeleitet und mit den Folieninhalten beantwortet.

## Fehlendes Transkript und ausgeschlossene Quellen

- Für Lecture 10 ist **kein Transkript** bereitgestellt worden; der Lernzettel ist **folienbasiert**.
- Das angebotene Ersatztranskript heißt **„Security Engineering and Threat Modeling“ vom 16.10.2026** und behandelt Grundbegriffe und Threat Actors, nicht Cache-Angriffe, Meltdown, Spectre oder TPM.
- Dieses frühere Transkript wird **nicht** verwendet, auch nicht für angebliche mündliche Testhinweise.
- `Lecture 2.pdf`, `Lecture 4.pdf`, `Lecture1.pdf`, `lecture3.pdf`, `lecture 5.pdf`, `Preamble-Lecture 0.pdf`, `SecEng6`–`SecEng9`, `SecEng_VO_0.pdf`: der passende Foliensatz liegt vor, sie werden nicht ergänzend benutzt.

## Grenzen und auffällige Folienangaben

- Die Titelseite nennt **25W**, obwohl der Auftrag im 26W-Semester liegt; das wird nicht als Semesterbestätigung übernommen.
- Die Abschnittsüberschriften im Deck heißen **„Lecture 12“ (S. 11, Meltdown)** und **„Lecture 11“ (S. 21, Spectre)**, obwohl das Deck als Lecture 10 beginnt; die Seiten passen thematisch zusammen und werden der aktuellen Einheit zugeordnet.
- Die Zahlen auf S. 4 (1024 Sets, 8 Ways, 64 Byte pro Zeile) sind Folienbeispiel und werden nicht als reale CPU-Konfiguration ausgegeben.
- S. 6 verwendet „eviction set“ für das mit 8 Ways gefüllte Set; der Begriff wird so wiedergegeben, ohne eine zweite Definition zu erfinden.
- **Hinweise der Lehrperson** sind als Folienangaben markiert, weil kein Transkript existiert.
- Die ~5 ns / ~100 ns auf S. 7 sind Größenordnungen der Folie, keine gemessenen Werte dieser Umgebung.
- S. 38 markiert Seitenkanäle als laut Herstellern „out of scope“ in TEEs; das wird als Herstellerposition wiedergegeben.
- Die Aussage „no mitigation“ für Spectre auf S. 22 wird zusammen mit S. 27 (Hardware-Fixes, Performancekosten) gelesen.
- Externe Literatur (Anderson, YouTube-Link auf S. 47) wird nicht als zusätzliche Quelle benutzt.

## Artefaktvertrag

- `lernzettel.tex`: einzige LaTeX-Quelle, Deutsch mit englischen Fachbegriffen wie auf den Folien.
- `lernzettel.pdf`: schlichtes A4-Dokument, höchstens sechs Seiten.
- Reihenfolge: Muss ich wissen → Hinweise der Lehrperson → Gut zu wissen → Selbsttest.
- Pro Themenblock höchstens fünf ein-sätzige Stichpunkte; genau zehn Selbsttestfragen mit Antworten.
- Qualitätsprüfung: automatischer Stichpunkt-, Fragen- und Reihenfolgecheck (19 Blöcke, keiner über fünf Punkte, zehn Fragen, Reihenfolge korrekt), zweimaliger fehlerfreier Build ohne Overfull-/Underfull-Warnung, alle vier Seiten gerendert und auf Textgrenzen geprüft.
- Unabhängige Gegenprüfung gegen sämtliche Foliendateien mit eingearbeiteten Korrekturen: Genus- und Numerusfehler, Praxisfehler „eigenes Krypto“, doppeltes Thema im Plundervolt-Block (jetzt eigener Fazit-Block mit S. 28), fehlender XOR-Bezug auf S. 9, Beleg für den Root-Nutzer auf S. 42 aus der Folienbeschriftung „Root-user Undervolt“, aufsteigende Seitenfolge in Abschnitt 3.
- Drei Befunde der Gegenprüfung wurden verworfen, weil der Code und die Zahlen auf den Folien stehen, aber im Textexport fehlen: der Meltdown-Code auf S. 17, die Werte 928309183902 und array_size 100 auf S. 24 sowie das Label „Root-user“ auf S. 42.
