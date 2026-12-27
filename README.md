# Chief of Staff

Dit eget arbejdsoverblik på din egen computer: dagens møder, tre vigtigste opgaver, sorteret indbakke og frister på én side. Claude henter det fra **din** Outlook og Todoist.

*In English: a local, read-only work dashboard in Danish. Claude Code pulls your own Outlook and Todoist data through your own connectors and writes it to a file on your computer.*

> **Første version.** Siden er testet med opdigtede data, men opsætningen med rigtige konti er helt ny. Driller noget, så skriv gerne under Issues, uden private oplysninger.

## Det skal du bruge

- [Claude Code](https://code.claude.com/docs/en/overview), enten i Claude-appen til computeren eller i terminalen, logget ind med din Claude-konto
- Outlook, Todoist eller begge dele. En gratis Todoist-konto er nok.

En privat Outlook-konto kan forbindes direkte på Claude Free, Pro, Max og Ultra, men ikke på Team og Enterprise. Bruger du en arbejdskonto, skal virksomhedens Microsoft-administrator godkende forbindelsen én gang.

## Kom i gang

1. Klik på **Code** og **Download ZIP** her på GitHub, og pak filen ud. Du kan også bruge `git clone`.
2. Forbind Microsoft 365 og Todoist under [forbindelser i Claude](https://claude.ai/customize/connectors).
3. Åbn mappen i Claude Code. I Claude-appen vælger du fanen Code og derefter mappen.
4. Skriv `/opsaet`, og svar på spørgsmålene.
5. Åbn `index.html` i din browser.

Skriv `/opdater`, når du vil have nye tal, og genindlæs siden. Hubben opdaterer ikke sig selv.

## Hvad viser den?

| Side | Viser |
|---|---|
| I dag | Kalender syv dage frem, dagens tre vigtigste og dagens opgaver |
| Indbakke | De 25 nyeste mails, som Claude har sorteret i fire bunker |
| Opgaver | Forfaldne, i dag og de næste dage |

Mangler du en af forbindelserne, bliver den del skjult. Hubben viser aldrig eksempeltal.

## Dine data

- Claude læser afsender, emne og de første linjer af dine mails samt aftaler og opgaver. Det bliver behandlet af Claude efter vilkårene for din Claude-konto.
- Resultatet gemmes i mappen `data` på din computer. Mappen er udelukket fra Git, men **send den aldrig videre**, heller ikke i en ZIP.
- Siden henter intet fra nettet og kan ikke sende noget. Der er ingen nøgler eller adgangskoder i filerne.
- Claude har besked på kun at læse. Vil du være helt sikker, så slå skriveværktøjerne fra under forbindelsens værktøjstilladelser i Claude.
- Bruger du en arbejdskonto, så følg din arbejdsplads' regler for AI og data.

**Fjern den igen:** slet mappen, og fjern forbindelserne i Claude, hvis du ikke bruger dem til andet.

## Hvis noget driller

- **Claude kan ikke finde Outlook eller Todoist:** tjek, at du er logget ind med samme Claude-konto som dér, hvor du forbandt dem. Start en ny session i mappen.
- **Hubben er tom:** kør `/opsaet`, og genindlæs siden.
- **Tallene er gamle:** kør `/opdater`, og genindlæs siden.

## Licens

[MIT](LICENSE). Du må bruge, ændre og dele koden, så længe licensteksten følger med.
