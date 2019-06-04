# Interne und externe Schnittstellen

---------

[Erläuterungen](https://github.com/JulVor/ISD-4.Semester-App-Development/wiki/Erlaeuterungen)  

---------

Die App bezieht mehrere externe Daten von [SYS01] und [SYS03]. SYS01 wird  
mit Firebase umgesetzt.

Daten | Quelle | Kommunikation | Datenformat | Details
------|--------|---------------|-------------|--------
Gruppen (Chat) | [SYS01] | HTTP (REST) | JSON | /channel
Dokumente | [SYS02] | HTTP (REST) | PNG/Docx/PDF | /documents
Kalender | [SYS03] | HTTP (REST) | iCalendar / Google Calendar | Externe Quelle
Deadlines | [SYS04] | HTTP (REST) | JSON | /deadlines
Projekte | [SYS05] | HTTP (REST) | JSON | /projects

### Dokumente

Bei den Dokumenten werden möglichst viele unterschiedliche Datentypen unterstütz. 


&rarr; [Bausteinsicht](https://github.com/JulVor/ISD-4.Semester-App-Development/wiki/Bausteinsicht)

