## Current 1.4.0 build - 03.09.2026.

Current production build adds **Account / Mail / Connection Rescue** and **Network Discovery / Asset Scanner V1-V5** while retaining all existing SysAdmin Hub modules. The public download artifact is ZgDataToolkit-1.4.0-win-x64.zip; ZgDataToolkit-latest-win-x64.zip points to the same current build.
# ZgData Toolkit Download

Službeni repozitorij za distribuciju aplikacije **ZgData Toolkit** i objavu stranice `toolkit.zgdata.hr`.

## Trenutna verzija

**1.3.0 - Printer Diagnostics & Repair**  
Objavljeno: 13.08.2026.

### Preuzimanje
- `ZgDataToolkit-1.3.0-win-x64.zip` - verzionirani produkcijski paket
- `documentation.pdf` - aktualne upute za korištenje i čitanje rezultata
- `release-notes.txt` - novosti i potpuna povijest verzija

> Od verzije 1.3.0 statična web-stranica se objavljuje samo iz `site/` foldera. Veliki ZIP ostaje izvan Azure Static Web Apps deploy foldera i preuzima se iz GitHub repozitorija, čime se izbjegava Azure Free plan limit veličine statičke aplikacije.

## Najvažnije mogućnosti verzije 1.3.0
- sve mogućnosti verzije 1.2.0
- Printer Diagnostics & Repair
- pregled printer queueova, statusa, portova, IP/host podataka i drivera
- mrežni printer probing i provjera print/service portova
- unavailable/warning i stale/duplicate kandidati
- safe Recommended fix za Windows default-printer management
- HTML printer report i Action log
- GDI/USER/handles process snapshot
- GDI test print s 0/1 smileyjem

DataBox target ostaje pripremljen i uključit će se nakon što virtualni server bude dostupan.

Potpuna povijest promjena nalazi se u [CHANGELOG.md](CHANGELOG.md).

Podrška: `toolkit@zgdata.hr`
