# ITPE3200 Project Documentation 
### Group: WebApp Best Group

Lenke til OneDrive Word dokument: [**Word**](https://hioa365-my.sharepoint.com/:w:/r/personal/inhau1960_oslomet_no/Documents/OsloMet%20H%C3%B8st%202026/ITPE3200%20WebApp/ITPE3200%20WebApp%20DeltMappe/ITPE3200%20Prosjekt%20Dokumentasjon%20WebApp%20Best%20Group.docx?d=waf0d7cbe03da4c96b1332c5cd0279fa7&csf=1&web=1&e=RdYDC0) og [**Generell mappe**](https://hioa365-my.sharepoint.com/:f:/r/personal/inhau1960_oslomet_no/Documents/OsloMet%20H%C3%B8st%202026/ITPE3200%20WebApp/ITPE3200%20WebApp%20DeltMappe?d=w21d76fa95b324ae192aba1b092fa3e9b&csf=1&web=1&e=hYte1W)


## Databasestruktur og tilgang - ansvarlig: navn (~400 ord)
Tilhørende issue: [#46](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/46)

## Arkitektur og beslutningslogg - ansvarlig: navn (~400 ord)
Tilhørende issue: [#47](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/47)

## Kravanalyse og sporbarhetsmatrise - ansvarlig: navn (~400 ord)
Tilhørende issue: [#48](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/48)

## Sikkerhet, robusthet og testing - ansvarlig: navn (~400 ord)
Tilhørende issue: [#49](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/49)

## KI-bruk og verifisering - ansvarlig: navn (~300 ord)
Tilhørende issue: [#50](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/50)

## Brukeropplevelse, konklusjon og refleksjon - ansvarlig: navn (~500 ord)
Tilhørende issue: [#51](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/51)

## Kjøreinstruksjoner, testbrukere og test på ren maskin - ansvarlig: navn (~300 ord)
Tilhørende issue: [#52](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/52)






## Innholdsfortegnelse

- [1. Tittel og administrative opplysninger](#1-tittel-og-administrative-opplysninger)
- [2. Kravsanalyse og sporbarhetsmatrise](#2-kravsanalyse-og-sporbarhetsmatrise)
  - [2.1 Verdiforslag og målgruppe](#21-verdiforslag-og-målgruppe)
  - [2.2 Kravsporbarhetsmatrise](#22-kravsporbarhetsmatrise)
- [3. Systemarkitektur og beslutningslogger for tekniske valg](#3-systemarkitektur-og-beslutningslogger-for-tekniske-valg)
  - [3.1 Systemarkitekturdiagrammer](#31-systemarkitekturdiagrammer)
  - [3.2 Sammenligning av arkitekturene](#32-sammenligning-av-arkitekturene)
  - [3.3 Arkitektoniske beslutningslogger (ADR-er)](#33-arkitektoniske-beslutningslogger-adr-er)
- [4. Databasestruktur og datatilgang](#4-databasestruktur-og-datatilgang)
  - [4.1 Entitet-relasjonsdiagram (ER-diagram)](#41-entitet-relasjonsdiagram-er-diagram)
  - [4.2 Datatilgang, repository-mønster og API-tjenestelag](#42-datatilgang-repository-mønster-og-api-tjenestelag)
- [5. Funksjonsoversikt og sporbarhet](#5-funksjonsoversikt-og-sporbarhet)
  - [5.1 Grundig gjennomgang av CRUD-operasjoner](#51-grundig-gjennomgang-av-crud-operasjoner)
    - [5.1.1 Underapplikasjon 1: MVC](#511-underapplikasjon-1-mvc)
    - [5.1.2 Underapplikasjon 2: API og SPA](#512-underapplikasjon-2-api-og-spa)
  - [5.2 Arbeidsflytdiagram: Hvordan ulike brukerroller bruker applikasjonen](#52-arbeidsflytdiagram-hvordan-ulike-brukerroller-bruker-applikasjonen)
- [6. Sikkerhet, robusthet og testing](#6-sikkerhet-robusthet-og-testing)
  - [6.1 Flyt for autentisering og autorisasjon](#61-flyt-for-autentisering-og-autorisasjon)
  - [6.2 Strategi for feilhåndtering og validering av inndata](#62-strategi-for-feilhandtering-og-validering-av-inndata)
  - [6.3 Strategi for enhetstesting](#63-strategi-for-enhetstesting)
- [7. KI-bruk og verifisering](#7-ki-bruk-og-verifisering)
  - [7.1 Metodikk for bruk av KI](#71-metodikk-for-bruk-av-ki)
  - [7.2 Logg over verifisering og forbedringer](#72-logg-over-verifisering-og-forbedringer)
- [8. Brukeropplevelse, brukervennlighet og tilgjengelighet](#8-brukeropplevelse-brukervennlighet-og-tilgjengelighet)
- [9. Konklusjon og egenrefleksjon](#9-konklusjon-og-egenrefleksjon)

---

## 1. Tittel og administrative opplysninger

**Ansvarlig:** navn · **Omfang:** ca. 150–250 ord  
**Tilhørende issues:** [#52](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/52), [#53](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/53)

Oppgi prosjektnavn, valgt oppgave, anonymiserte kandidat-ID-er, teknologistakk og versjoner. Beskriv hvordan applikasjonen startes, hvilke testbrukere som finnes, og hvordan leveringspakken klargjøres. Ikke ta med ekte passord eller andre hemmeligheter i rapporten.

---

## 2. Kravsanalyse og sporbarhetsmatrise

**Ansvarlig:** navn · **Omfang:** ca. 300–500 ord  
**Tilhørende issue:** [#48](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/48)

### 2.1 Verdiforslag og målgruppe

Beskriv hvilket problem LearnToDev løser, hvem målgruppen er, og hvilke behov applikasjonen dekker. Ta med eksempler på typiske brukssituasjoner.

### 2.2 Kravsporbarhetsmatrise

Lag en matrise over funksjonelle og ikke-funksjonelle krav. For hvert krav oppgir dere status — oppnådd, delvis oppnådd eller utelatt — og begrunner statusen. Knytt kravene til relevante funksjoner eller issues der det passer.

---

## 3. Systemarkitektur og beslutningslogger for tekniske valg

**Ansvarlig:** navn · **Omfang:** ca. 400–700 ord  
**Tilhørende issues:** [#11](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/11), [#37](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/37), [#41](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/41), [#42](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/42)

### 3.1 Systemarkitekturdiagrammer

Ta med arkitekturdiagrammer som viser de faktiske komponentene og grensene mellom dem. Forklar én konkret forespørsel gjennom systemet, fra brukerhandling til datatilgang og tilbake til brukergrensesnittet. Bruk faktiske fil- og klassenavn.

### 3.2 Sammenligning av arkitekturene

Hvis prosjektet faktisk inneholder både MVC- og API/SPA-underapplikasjoner, sammenlign dataflyt, tilstandshåndtering og hvordan sidene vises. Hvis én av arkitekturene ikke finnes i prosjektet, forklar dette i stedet for å beskrive en ikke-eksisterende løsning.

### 3.3 Arkitektoniske beslutningslogger (ADR-er)

Dokumenter minst to viktige tekniske beslutninger. For hver beslutning beskriver dere kontekst, alternativer, valgt løsning, begrunnelse og ulemper eller kompromisser.

**Tilhørende issues:** [#3](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/3), [#5](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/5), [#32](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/32)

---

## 4. Databasestruktur og datatilgang

**Ansvarlig:** navn · **Omfang:** ca. 300–500 ord  
**Tilhørende issues:** [#9](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/9), [#10](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/10), [#12](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/12), [#19](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/19), [#20](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/20)

### 4.1 Entitet-relasjonsdiagram (ER-diagram)

Legg inn et ER-diagram som viser databasens faktiske entiteter, primær- og fremmednøkler, datatyper og relasjoner. Diagrammet må samsvare med EF Core-modellene og `DbContext`-konfigurasjonen.

### 4.2 Datatilgang, repository-mønster og API-tjenestelag

Beskriv hvordan `DbContext` er konfigurert, hvordan data hentes og lagres, og hvordan repositories og eventuelle tjenestelag brukes. Ta med et kort kodeeksempel fra prosjektet som viser en databaseforespørsel og hvordan feil håndteres. Ikke beskriv et API-tjenestelag dersom prosjektet ikke har et slikt lag.

---

## 5. Funksjonsoversikt og sporbarhet

**Ansvarlig:** Bjørnar Reime · **Omfang:** ca. 450–750 ord  
**Tilhørende issues:** [#15](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/15), [#25](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/25), [#27](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/27), [#28](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/28), [#30](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/30), [#31](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/31)

LearnToDev har tre domenemodeller med full CRUD for admin: `School`,
`StudyQuestion` og `Job`. Spilleren bruker de samme dataene uten å endre dem.
Hen tar eksamen på en skole og ser hvilke jobber eksamenene har låst opp.
Hvilket krav hver funksjon oppfyller, og hvor det er gjort i koden, står i sporbarhetsmatrisen i [2.2](#22-kravsporbarhetsmatrise).
Den gjentas ikke her. I stedet går vi grundig gjennom én modell, viser N:M-relasjonen i praksis og tegner arbeidsflyten for hver rolle.

### 5.1 Grundig gjennomgang av CRUD-operasjoner

**Valgt domenemodell:** spørsmål med svaralternativer. I underapplikasjon 2 heter den `StudyQuestion` med `AnswerOption`, laget i [#22](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/22). Til slutt viser vi N:M-relasjonen mellom `Job` og `School` fra [#23](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/23).

#### 5.1.1 Underapplikasjon 1: MVC

Underapplikasjon 1 ligger i et eget repo, `fast-lane-mvc` (prosjektet `src/FastLane.Web`). Den er tynnere enn underapplikasjon 2. Gruppa leste først oppgaven som MVP i stedet for MVC, og gikk sent over til en MVC-arkitektur (se 9.1). Derfor har MVC-appen ikke full CRUD for spørsmål. Der heter modellen `Question`, med svaralternativene som en liste og `CorrectIndex` for riktig svar.

**Create.** Det finnes ikke noe skjema for å opprette spørsmål. `QuestionSeeder` leser dem fra JSON-filer i `Data/Seed/Questions` ved oppstart. Det eneste spilleren oppretter, er et svar. Skjemaet poster til `GameController.Answer`, som har `[ValidateAntiForgeryToken]` og sjekker `ModelState.IsValid` på `AnswerInputModel`. Ugyldige data gir 400. Er svaret gyldig, lagres en `Submission`, og controlleren sender en redirect til `Result` (Post/Redirect/Get), så en oppdatering i nettleseren ikke sender svaret på nytt.

**Read.** `GameController.Building` trekker et tilfeldig spørsmål på serveren og lager en `QuestionViewModel` uten riktig svar og forklaring, så fasiten aldri havner i HTML-en. Razor bygger siden på serveren. `Result` viser etterpå svaret, fasiten og forklaringen med `AnswerResultViewModel`.

**Update og Delete** finnes ikke i MVC-appen. Full CRUD for spørsmål finnes i underapplikasjon 2.

#### 5.1.2 Underapplikasjon 2: API og SPA

Alle spørsmålsendepunktene ligger i `QuestionsController`. `[Authorize(Roles = Roles.Admin)]` står på klassen, fordi `QuestionDto` inneholder fasiten (`IsCorrect`). Spillere får spørsmålene gjennom `GET api/game/exams/{schoolId}` i stedet. Der lager `ExamService` en `ExamQuestionDto` uten fasit.

| Handling | Endepunkt | Svar |
| --- | --- | --- |
| Les og søk | `GET api/questions?search=&schoolId=` | 200 |
| Les én | `GET api/questions/{id}` | 200 eller 404 |
| Opprett | `POST api/questions` | 201 med `Location`, eller 400 |
| Oppdater | `PUT api/questions/{id}` | 204, 400 eller 404 |
| Slett | `DELETE api/questions/{id}` | 204 eller 404 |

**Opprett, steg for steg.** Admin fyller ut `QuestionForm` på `/admin/questions`. Før noe sendes, sjekker `handleSubmit` de samme reglene som serveren: skole valgt, tekst og forklaring fylt ut, og nøyaktig ett riktig svar. Skjemaet sender så en `SaveQuestionDto` med `createQuestion` i `questionService.ts`, som går gjennom `apiClient`, og innloggingscookien følger med. På serveren validerer `[ApiController]` attributtene på DTO-en (lengder, 2–4 svaralternativer). Deretter kjører den `Validate`, som kaller `StudyQuestionValidator` for regelen om ett riktig svar. Controlleren sjekker også at skolen finnes. En ukjent `SchoolId` legges i `ModelState`, så klienten får 400 i samme format som de andre valideringsfeilene i stedet for 500 fra fremmednøkkelen. Er alt gyldig, gjør `QuestionMapper` DTO-en om til en modell, repositoryet lagrer den, og spørsmålet hentes på nytt så skolenavnet er med i svaret (201). Feiler valideringen, gjør `fieldErrorsFrom` om feltnavnene, og hver feil vises ved feltet sitt. Ved suksess hentes listen på nytt.

**Les, oppdater og slett** følger samme mønster. Listen kan søkes på tekst og filtreres på skole ([#25](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/25)). Filtreringen skjer på serveren: `StudyQuestionRepository.SearchAsync` bygger spørringen, så databasen gjør jobben. `StudyQuestionRepository.UpdateAsync` erstatter alle svaralternativene, så admin kan legge til, fjerne og endre dem i én lagring. Før sletting må admin bekrefte i en dialog.

**N:M i praksis: skolekrav på jobber.** `Job` og `School` er koblet gjennom koblingstabellen `JobRequirement`, med sammensatt nøkkel (`JobId`, `SchoolId`). I `AdminJobsPage` krysser admin av skolene jobben krever, og skjemaet sender bare en liste med `requiredSchoolIds`. `JobsController` sjekker at alle id-ene finnes, fjerner duplikater og lager én `JobRequirement` per skole. Ved oppdatering erstatter `JobRepository.UpdateAsync` hele kravlisten. `JobDto` sender skolene tilbake med navn, så tabellen kan vise for eksempel «Krever: Backend, Database». Den samme relasjonen brukes av `JobService` for å avgjøre om en jobb er åpen eller låst for spilleren.

### 5.2 Arbeidsflytdiagram: Hvordan ulike brukerroller bruker applikasjonen

**Spiller.** Spilleren går mellom skolene og jobbene. Det viktigste beslutningspunktet er om eksamen er bestått, fordi det avgjør hvilke jobber som blir åpne. Spilleren kan ta en åpen jobb og si den opp igjen ([#31](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/31)). Rollene i dette avsnittet gjelder underapplikasjon 2. MVC-appen har ingen innlogging i spillet, og alle spiller som samme standardspiller.

```mermaid
flowchart TD
    A[Logg inn] --> B[Startside: nåværende jobb og beståtte eksamener]
    B --> C[Skoler]
    C --> D[Start eksamen: 5 tilfeldige spørsmål]
    D --> E[Lever svarene]
    E --> F{4 eller 5 riktige?}
    F -- Ja --> G[Lagres som bestått]
    F -- Nei --> H[Se resultat, fasit og forklaring]
    G --> H
    H --> C
    B --> I[Jobber]
    I --> J{Bestått alle skolene jobben krever?}
    J -- Nei --> K[Låst, med årsak]
    J -- Ja --> L[Ta jobben]
    L --> M[Si opp]
    K --> I
    M --> I
```

**Admin.** Admin kan alt spilleren kan, og vedlikeholder i tillegg innholdet. De tre adminsidene virker likt: samme skjema brukes til ny og endring, og alt valideres både i klienten og på serveren.

```mermaid
flowchart TD
    A[Logg inn som admin] --> B[Adminside]
    B --> C[Skoler]
    B --> D[Spørsmål]
    B --> E[Jobber]
    D --> F[Søk på tekst og filtrer på skole]
    F --> G
    C --> G[Opprett, rediger eller slett]
    D --> G
    E --> G
    G --> H{Gyldig i klient og på server?}
    H -- Nei --> I[Feilen vises ved feltet]
    I --> G
    H -- Ja --> J[Lagret, listen hentes på nytt]
```

---

## 6. Sikkerhet, robusthet og testing

**Ansvarlig:** navn · **Omfang:** ca. 400–650 ord  
**Tilhørende issues:** [#14](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/14), [#16](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/16), [#17](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/17), [#34](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/34), [#35](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/35)

### 6.1 Flyt for autentisering og autorisasjon

Beskriv hvordan brukere logger inn, hvordan identiteten opprettholdes, og hvordan roller eller tilgangskontroller begrenser handlinger. Skill mellom autentisering (hvem brukeren er) og autorisasjon (hva brukeren får gjøre).

### 6.2 Strategi for feilhåndtering og validering av inndata

Forklar hvilken validering som skjer på klienten og serveren, hvordan ugyldige data håndteres, og hvordan uventede feil logges og vises til brukeren. Oppgi relevante eksempler fra den faktiske løsningen.

### 6.3 Strategi for enhetstesting

Beskriv testverktøyene, hva slags logikk som testes, og hvordan positive og negative scenarioer dekkes. Ta med en tabell med test-ID, testet enhet/metode, testtype, scenario og forventet resultat. Oppgi faktisk antall tester; ikke hev at et minstekrav er oppfylt uten å kontrollere det.

**Tilhørende issues:** [#34](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/34), [#35](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/35)

---

## 7. KI-bruk og verifisering

**Ansvarlig:** Jørgen Eide Anskau · **Omfang:** ca. 250–450 ord
**Tilhørende issue:** [#50](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/50)

### 7.1 Metodikk for bruk av KI

Gruppa brukte hovedsakelig Claude som sparringspartner for å forstå konsepter, utforske løsninger og få forslag til kode. KI ble brukt både til backend og frontend, blant annet til autentisering, tjenestelag, testing, React-komponenter og dokumentasjon. Vi ga avgrensede spørsmål med relevant kontekst, og brukte ikke svarene som en autoritativ fasit. Den som jobbet med oppgaven, gikk gjennom forslaget, tilpasset det til prosjektets navngiving og arkitektur, og tok selv beslutningen om hva som skulle beholdes.

Arbeidet ble dokumentert fortløpende i [KI-loggen](KI-logg.md). Der beskriver vi dato, verktøy, spørsmål, hva som ble brukt og hvordan resultatet ble kontrollert. Dette gjorde det mulig å skille mellom forklaringer som hjalp oss å lære, og kode eller tekst som faktisk ble tatt inn i prosjektet.

### 7.2 Logg over verifisering og forbedringer

Et eksempel er `AuthController` og Identity-seedingen. Claude forklarte DTO-er, cookie-innstillinger, roller og forskjellen på statuskodene 401 og 403. Forslagene ble tilpasset underveis, blant annet ved å bruke rollen `Player`, som var gruppas eget valg. Vi testet endepunktene i Swagger og med `curl`, og kontrollerte registrering, innlogging, feil passord, låst konto og tilgang som admin eller spiller. `dotnet build` og `dotnet test` ga henholdsvis 0 advarsler og 22 av 22 beståtte tester.

Et annet eksempel er `JobEligibilityService` (etter forenklingen i ADR 7 heter den `JobService`). Claude foreslo interface, service, logging og tester, men gjennomgangen avdekket at reglene måtte presiseres. Vi endret blant annet skoleregelen slik at alle skolekrav måtte være oppfylt, og forkastet en endring fra `>` til `>=` da testene viste feil oppførsel. Etter code review ble løsningen utvidet med flere tester og repository-metoder. Sluttresultatet ble kontrollert med bygging og 35 av 35 beståtte tester.

På frontend fikk vi hjelp til `apiClient`, `ApiError`, valideringsmeldinger og responsivt design. Da TypeScript og lint fant feil import, feil feltnavn og en utdatert rute, rettet vi dette mot de faktiske DTO-ene og controllerne. Vi kjørte `tsc`, ESLint og build, og sjekket menyen ved 375 piksler. KI-forslag ble dermed enten endret, kontrollert mot koden eller forkastet før de ble tatt i bruk.

---

## 8. Brukeropplevelse, brukervennlighet og tilgjengelighet

**Ansvarlig:** navn · **Omfang:** ca. 250–450 ord  
**Tilhørende issues:** [#15](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/15), [#25](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/25), [#27](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/27), [#31](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/31)

Beskriv utformingen av grensesnittet, hvordan det fungerer på ulike skjermstørrelser, og hvilke hensyn dere tok til brukervennlighet og tilgjengelighet. Ta med konkret evaluering eller tilbakemelding hvis dere gjennomførte det. Hvis dere ikke testet med brukere, forklar hvordan dere ville gjort det.

---

## 9. Konklusjon og egenrefleksjon

**Ansvarlig:** navn · **Omfang:** ca. 200–350 ord  
**Tilhørende issue:** [#51](https://github.com/dev-fast-lane/LearnToDevDumbedDown/issues/51)

Oppsummer hva prosjektet har oppnådd, hvilke tekniske utfordringer som var størst, og hva gruppa lærte. Vurder gjenstående teknisk gjeld og hva dere ville prioritert videre dersom prosjektet skulle utvikles mer.