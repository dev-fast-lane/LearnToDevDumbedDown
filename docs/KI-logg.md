# KI-logg
Her er en oversikt over hvilke AI verktøy som har blitt brukt til å hjelpe oss å lage dette, og hva som ble spurt.

### Eksempel / Ingvald
```
Dato: 29-10-2026
Verktøy brukt: Chat-GPT/Sikt-KI-chat
Hva ble spurt: Hvordan skrive en lenke til en GitHub-issue i Markdown.
Hva ble brukt: Forslaget om å bruke `#nummer` i rapportmalen.
Verifisering: La teksten inn i en Markdown-fil og sjekket at `#71` ble klikkbar på GitHub og åpnet riktig issue.

Copy/paste:
Dato:
Verktøy brukt: Claude/ Chat-GPT/ Sikt-KI-chat/ osv.
Hva ble spurt:  
Hva ble brukt:
Verifisering:
```
### Jørgen
```
Dato:
Verktøy brukt: Claude/ Chat-GPT/ Sikt-KI-chat/ osv.
Hva ble spurt:  
Hva ble brukt:
Verifisering:
```
### Bjørnar
```
Dato: 06-11-2026
Verktøy brukt: Claude
Hva ble spurt: Veiledning steg for steg til AuthController (#57): DTO-er, endepunktene for innlogging, registrering, utlogging og me, og cookie-innstillingene.
Hva ble brukt: DTO-ene, AuthController og cookie-innstillingene skrev jeg selv etter forslag og forklaring fra Claude. Claude rettet feil navn på et felt i DTO-ene, la inn kommentarene i AuthController, og oppdaterte README og docs/login.md.
Verifisering: Testet endepunktene i Swagger. Claude kjørte også alle endepunktene mot en midlertidig database, med feil input, feil passord og låst konto, og sjekket at cookien har HttpOnly og SameSite=Strict. dotnet build ga 0 advarsler, og dotnet test ga 22 av 22 bestått.

Dato: 10-11-2026
Verktøy brukt: Claude
Hva ble spurt: Veiledning steg for steg til API-tjenestelaget i React (#64): felles klient (apiClient), feilhåndtering av ProblemDetails (ApiError) og authService, med en grundig gjennomgang av koden.
Hva ble brukt: Filene skrev jeg selv etter kodeforslag og forklaring fra Claude. Claude kjørte API-et for å se hvordan feilene faktisk ser ut før feilhåndteringen ble laget, foreslo kommentarene og skrev PR-teksten.
Verifisering: tsc og eslint ga 0 feil. Claude kalte authService gjennom Vite-proxyen mot API-et med en midlertidig database: feil passord, valideringsfeil, svakt passord, registrering, me, logout og innlogging. Alle ga riktig svar eller ApiError, og cookien var ikke synlig for JavaScript. Søk viste ingen fetch utenfor src/services.

Dato: 23-11-2026
Verktøy brukt: Claude
Hva ble spurt: Veiledning steg for steg til startskjermen (#15): PlayerStatusDto, GameController med GET api/game/status, typen og gameService i React, og StartPage med betinget visning. Fikk også hjelp til å kjøre npm i riktig mappe.
Hva ble brukt: DTO-en, controlleren, typen og gameService skrev jeg selv etter kodeforslag og forklaring fra Claude. StartPage fikk jeg som hel fil fra Claude etter at jeg ba om det, og gikk gjennom den. Claude skrev kommentarene i StartPage og GameController og ryddet bort package-lock-endringer som npm hadde laget.
Verifisering: dotnet build ga 0 advarsler og dotnet test 9 av 9. npm run lint og npm run build ga 0 feil. Testet startsiden i nettleseren som player. Claude kalte endepunktet mot en midlertidig database (401 uten innlogging, og én spiller selv etter flere kall), og testet startsiden gjennom Vite-proxyen både uten og med jobb og beståtte eksamener.

Dato: 27-11-2026
Verktøy brukt: Claude
Hva ble spurt: Veiledning steg for steg til CRUD for Job med skolekrav (#23): JobDto og SaveJobDto, JobsController med sjekk av ukjente skoler, typen og jobService i React, og admin-siden med avkrysning for skolene.
Hva ble brukt: DTO-ene, JobsController, typen, jobService, ruten og lenken skrev jeg selv etter kodeforslag og forklaring fra Claude. AdminJobsPage fikk jeg som hel fil fra Claude, bygd på samme mønster som AdminSchoolsPage, og gikk gjennom den. Claude sjekket med en midlertidig test at JobRepository.UpdateAsync bytter ut skolekravene riktig før controlleren ble laget.
Verifisering: dotnet build ga 0 advarsler og dotnet test 21 av 21. npm run lint og npm run build ga 0 feil. Claude kalte alle endepunktene mot en midlertidig database: 401 og 403 uten admin, 201 med duplikat fjernet, 400 for ukjent skole og tomt navn, PUT som byttet og fjernet krav, 404 for jobb som ikke finnes, og sletting der spilleren ble arbeidsledig. Claude testet også admin-siden i nettleseren: opprette med skoler, redigere med riktige bokser krysset av, tomt navn og sletting.

Dato: 27-11-2026
Verktøy brukt: Claude
Hva ble spurt: Hjelp til rapportkapittel 5 (#55): CRUD-gjennomgang av StudyQuestion, N:M-relasjonen mellom Job og School, og arbeidsflytdiagram for spiller og admin.
Hva ble brukt: Claude leste koden og foreslo teksten, endepunkttabellen og de to mermaid-diagrammene. Jeg la dem inn i rapportmalen og ryddet bort malteksten.
Verifisering: Claude sjekket påstandene mot koden (QuestionsController, SaveQuestionDto, StudyQuestionValidator, QuestionForm, StudyQuestionRepository.UpdateAsync, JobsController og ExamDtos). At å ta og si opp jobb ikke er ferdig (#31), står tydelig i teksten. Kapittelet er på cirka 650 ord uten diagrammene.

Dato: 27-11-2026
Verktøy brukt: Claude
Hva ble spurt: Veiledning til validering og logging i API-et (#39): hvilke DTO-er som manglet norske meldinger eller validering, og hvilke avviste handlinger som ikke ble logget.
Hva ble brukt: Claude kartla API-et og ga kodeforslag. Jeg byttet til norske meldinger i SaveQuestionDto, SaveAnswerDto, StudyQuestionValidator og QuestionsController, la til validering i ExamAnswerDto, og la inn LogWarning for avviste handlinger i ExamService, JobService, QuestionsController og AuthController. Loggene bruker bare id-er, ikke brukernavn eller e-post. Claude hjalp meg å rette to feil underveis: en løkke i ExamService som ble kuttet av, og to suksesslinjer i QuestionsController som var byttet ut.
Verifisering: dotnet build ga 0 advarsler og dotnet test 44 av 44. En test fanget at Delete svarte 404 også når spørsmålet fantes, før det ble rettet. Claude sendte 14 avviste forespørsler mot API-et med en midlertidig database og sjekket statuskode (400, 401, 404 eller 409), norsk melding og logglinje for hver.

Dato: 29-11-2026
Verktøy brukt: Claude
Hva ble spurt: Kontroll av fargekontrast og språk i React-appen til rapportkapittel 8.
Hva ble brukt: Claude regnet ut kontrasten for fargene i index.css og fant at hvit tekst på oransje (3,0:1) og oransje på lys oransje (2,8:1) var under WCAG AA. Claude byttet --color-primary til #c2410c og hover til #9a3412, og satte lang="no" i index.html.
Verifisering: Kontrasten ble regnet ut på nytt: 5,2:1 for hvit på oransje og 4,7:1 for oransje på lys oransje. npm run build gikk uten feil.
```
### Sebastian
```
Dato: 26-10-2026
Verktøy brukt: Claude
Hva ble spurt: Hjelp til å balansere spilltallene (#3): lønn, husleie, eksamenspris og tid.
Hva ble brukt: Regnemetoden «lønn = husleie + det som er igjen per dag» og sjekktabeller. Tallene og reglene valgte jeg selv.
Verifisering: Regnet gjennom netto per dag og antall dager til eksamen for hvert nivå, og sjekket at hver jobb har råd til sin bolig, men ikke neste.

Dato: 29-10-2026
Verktøy brukt: Claude
Hva ble spurt: Hvordan JSON fungerer, og hvordan formatet bør se ut for skoler og spørsmål (#11).
Hva ble brukt: Forklaring av JSON-syntaks og forslag til strukturen i malene.
Verifisering: Sjekket at feltnavnene matcher modellklassene, og at filene er gyldig JSON. Rettet etter review fra gruppa.

Dato: 30-10-2026
Verktøy brukt: Claude
Hva ble spurt: Hjelp til å skrive beslutningsloggen for spillreglene (#5).
Hva ble brukt: Utkast til ADR-ene, som jeg gikk gjennom og endret.
Verifisering: Sammenlignet hver ADR med docs/spilltall.md og kravene i saken.

Dato: 01-11-2026
Verktøy brukt: Claude
Hva ble spurt: Lære hvordan enhetstester og mocking fungerer med xUnit og Moq (#47).
Hva ble brukt: Forklaringer av interface, konstruktør, lambda, Setup, Verify og .Object, og eksempeltesten i Examples/ som jeg bygde steg for steg.
Verifisering: Kjørte dotnet test (2 av 2 bestått) og dotnet build (0 advarsler). Så at testen feilet når forventet og faktisk verdi var ulike.

Dato: 04-11-2026
Verktøy brukt: Claude
Hva ble spurt: Hjelp til DbInitializer (#12). Jeg gikk gjennom koden steg for steg og fikk forklart hver del: JSON-lesing med System.Text.Json, async/await, streams, output-mappen og CopyToOutputDirectory, og hvordan EF Core kobler jobber til skolenivåer og andre jobber.
Hva ble brukt: Lesingen av JSON-filene og feilhåndteringen skrev jeg selv etter forklaringen. Claude genererte innholdet i seed-filene (spørsmål og svar) og de repeterende delene av jobbseedingen (jobber, oppgaver og krav). Jeg fikk forklart hver blokk før jeg tok den inn. Valget om å ha jobbene i koden og skolene i JSON tok jeg selv etter å ha vurdert fordeler og ulemper.
Verifisering: Bygget med 0 feil og 0 advarsler. Slettet databasen, startet appen og sjekket at alle tabellene fikk riktig antall rader, og at krav og jobbstige stemmer med spilltall og beslutningsloggen. Startet på nytt og sjekket at seedingen hoppes over. Gikk gjennom spørsmålene og oppgavene for faglige feil.

Dato: 06-11-2026
Verktøy brukt: Claude
Hva ble spurt: Hjelp til JobEligibilityService (#36), steg for steg: hva en service er og hvorfor vi har record, interface og klasse i hver sin fil, hva Task<T> og nullable-typer betyr, konstruktør-DI, LINQ (Any, Where, Select, OfType), structured logging og levetider i DI.
Hva ble brukt: Recorden JobEligibility skrev jeg selv. Interfacet prøvde jeg først selv, men forsøket hadde flere feil (async og metodekropp i interfacet, feil returtype og navngiving). Claude forklarte feilene og skrev den riktige versjonen. Claude skrev også klassen, de to reglene (skolenivå og forutsatte jobber), Evaluate og de to metodene med forklaring, og jeg la dem inn steg for steg. Til slutt la Claude inn registreringen i Program.cs, skrev testene (JobEligibilityServiceTests) og rettet jobbstigen i features_overview.md. Etter code review av PR #131 (Jørgen, med Claude) skrev Claude disse endringene: skoleregelen krever nå alle skolekrav (som forutsatte jobber) og teller bare det høyeste nivået per skole, CheckAllJobsAsync returnerer null for ukjent spiller, ny GetByIdWithSchoolProgressAsync som også ExamService bruker, Player.GetLevelPassed som felles hjelpemetode, GetCompletedJobIdsAsync returnerer HashSet, felles «A, B og C»-formulering i låseårsakene, LogDebug i stedet for LogInformation, og nye tester for flere krav og for repository-metoden.
Verifisering: dotnet build med 0 feil og 0 advarsler etter hvert steg. Før review: dotnet test 30 av 30 bestått, 8 av dem nye, og bytte av >= til > i skoleregelen ga 2 feilende tester. Etter review: dotnet build med 0 advarsler, dotnet test 35 av 35 bestått (13 nye totalt). Byttet < til <= i den nye skoleregelen og så at 4 tester feilet, og satte det tilbake.

Dato: 09-11-2026
Verktøy brukt: Claude
Hva ble spurt: Hjelp til roller og testbrukere (#17), steg for steg: forskjellen på roller og brukere i Identity, hvorfor seedingen må tåle å kjøre ved hver oppstart, RoleManager og UserManager, using og namespace, ControllerBase, cookie og claims, forskjellen på 401 og 403, og hva logging og DoD er til for.
Hva ble brukt: Claude og jeg jobbet sammen om å komme frem til løsningene. Claude foreslo stegene og koden for Roles, IdentitySeeder, kallet i Program.cs, rollen ved registrering og AdminController, og forklarte hver del. Jeg gikk gjennom forslagene, la dem inn, rettet byggefeil og testet underveis. Rollenavnet Player i stedet for Spiller valgte vi etter gruppas beslutning om engelsk i spillet.
Verifisering: dotnet build med 0 feil og 0 advarsler. Så i loggen at rollene og testbrukerne ble laget ved første oppstart. Registrerte en ny bruker i Swagger og fikk "roles": ["Player"] i svaret. Tilgangen til /api/admin/ping ga 401 uten innlogging, 403 som spiller og 200 som admin. Jeg testet i Swagger, og Claude kjørte de tre tilfellene med curl.

Dato: 11-11-2026
Verktøy brukt: Claude
Hva ble spurt: Hjelp til testene for JobEligibilityService (#48): hvilke kriterier som allerede var dekket av testene fra #36, Arrange–Act–Assert, hvorfor oppsettet for Office ligger i selve testen og ikke i konstruktøren, og hvordan ID-ene i en test med mocks henger sammen.
Hva ble brukt: Claude og jeg gikk gjennom kriteriene i saken mot testene som fantes, og fant at bare Office-testen manglet, og at ett kriterium var utdatert etter at regelen ble endret i #36. Claude forklarte oppsettet steg for steg og skrev Office-testen med egne konstanter for ID-ene etter at jeg ba om det. Jeg gikk gjennom testen og committet den.
Verifisering: dotnet build med 0 feil og 0 advarsler. dotnet test: 36 av 36 bestått.

Dato: 12-11-2026
Verktøy brukt: Claude
Hva ble spurt: Hjelp til innlogging, registrering og beskyttede ruter i React (#65), steg for steg: hva context er, hvorfor AuthContext deles i tre filer, interface i TypeScript, JSX, klient- mot servervalidering, og hvordan rutevakter med Outlet og Navigate fungerer.
Hva ble brukt: Claude og jeg jobbet sammen om å komme frem til løsningene. Jeg skrev authContext, useAuth og registreringssiden selv etter forklaring og hint, og Claude rettet feilene underveis. AuthProvider, håndteringen av feil fra Identity i registreringen, RequireAuth, RequireAdmin, rutene i App.tsx og den nye menyen i Layout foreslo Claude, og jeg la dem inn.
Verifisering: tsc, eslint og npm run build ga 0 feil. Testet registreringsskjemaet i nettleseren mot API-et.

Dato: 13-11-2026
Verktøy brukt: Claude
Hva ble spurt: Forenkle prosjektet til en enklere quiz-app som fortsatt kan dekke kravene R-01–R-12, i et nytt repo (LearnToDevDumbedDown) med kopi av Kanban-brettet (#58). Funksjonene som ikke var laget ennå (CRUD, søk, eksamen, jobbside) skal gruppa lage selv.
Hva ble brukt: Jeg valgte omfanget (bare skoler, spørsmål, eksamen og jobber, uten økonomi og bolig). Claude skrev om det som allerede var ferdig til den nye modellen: modellklassene, DbContext, en ny første migrering, seed-filene, repositoriene, JobService (regelen for låste jobber) og testene for dem, og fjernet koden for det som ble kuttet. Claude oppdaterte også docs og laget sakene på det nye brettet med omskrevet tekst.
Verifisering: dotnet build -warnaserror ga 0 advarsler, og dotnet test var grønn. npm run lint og npm run build ga 0 feil. Startet API-et på en tom database og sjekket at migreringen og seedingen gikk gjennom.

Dato: 23-11-2026
Verktøy brukt: Claude
Hva ble spurt: Veiledning steg for steg til CRUD for School (#24): DTO-er (record mot class), SchoolsController med statuskoder og roller, type og service i React, og admin-siden med liste, sletting og skjema for opprett og rediger.
Hva ble brukt: SchoolDto, SaveSchoolDto, GetById og typen og servicen i React skrev jeg selv etter forklaring. Claude viste GetAll, Create, Update og Delete i controlleren, rettet feil (manglende komma, feil rute og dobbel import) og skrev ferdig admin-siden (skjemaet og redigeringen) da jeg ba om det. Jeg gikk gjennom koden og la den inn.
Verifisering: dotnet build og npm run build ga 0 advarsler, og dotnet test var grønn. Claude testet endepunktene mot API-et (401, 403, 400, 201, 200, 204 og 404) og hele admin-siden i nettleseren: tomt navn, opprett, rediger, avbryt, slett og mobilbredde.

Dato: 26-11-2026
Verktøy brukt: Claude
Hva ble spurt: Veiledning steg for steg til eksamen (#28): DTO-er, ExamService med trekk og retting, endepunkter i GameController med ServiceResult og ProblemDetails, tester med Moq, og eksamenssiden i React med typer, service og en midlertidig skoleliste.
Hva ble brukt: Claude forklarte og viste koden for endepunktene, ToActionResult, testklassen, typene, gameService, ExamPage og SchoolsPage. Jeg la koden inn selv og rettet feil underveis (manglende hjelpemetode og dobbel import).
Verifisering: dotnet build og npm run build ga 0 advarsler, npm run lint var ren, og dotnet test ga 19 av 19. Claude testet eksamen i nettleseren: låst knapp til alt er besvart, 3 riktige gir ikke bestått og lagrer ikke, 4 riktige gir bestått og vises på startsiden, Ny eksamen, ukjent skole og ugyldig skole-id.

Dato: 27-11-2026
Verktøy brukt: Claude
Hva ble spurt: Veiledning steg for steg til skoleoversikten (#27): DTO, GetSchoolsAsync i ExamService, endepunktet GET api/game/schools, tester, og SchoolsPage med merke og knappetekst (betinget rendering, R-04).
Hva ble brukt: Claude forklarte og viste koden for DTO-en, servicen, endepunktet, to tester, typen, getGameSchools, CSS for merket og SchoolsPage. Jeg la koden inn selv.
Verifisering: dotnet build og npm run build ga 0 advarsler, npm run lint var ren, og dotnet test ga 21 av 21. Claude testet siden i nettleseren: riktig merke og knappetekst for bestått og ikke bestått skole, lenken til eksamen og mobilbredde.

Dato: 27-11-2026
Verktøy brukt: Claude
Hva ble spurt: Hjelp til å gjøre ferdig CRUD for spørsmål med svaralternativer (#22), med guiden i docs/guide-issue-22.md. Først veiledning steg for steg, deretter å skrive resten fordi saken blokkerte andre.
Hva ble brukt: Jeg skrev DTO-ene og valideringen (IValidatableObject) selv etter guiden. Claude skrev QuestionMapper, QuestionsController, StudyQuestionValidator, testene for validatoren og controlleren, og React-delen (typer, questionService, QuestionForm og AdminQuestionsPage), og løste konflikten med main da #24 kom inn (skolevalget ble en nedtrekksliste).
Verifisering: dotnet build ga 0 advarsler, og dotnet test var grønn (34 tester). npm run build og npm run lint ga 0 feil. Testet alle endepunktene mot API-et lokalt (401, 403, 400 ved to riktige svar og ukjent skole, 201, 204, 404), og opprettet, redigerte og slettet et spørsmål i admin-siden i nettleseren.

Dato: 27-11-2026
Verktøy brukt: Claude
Hva ble spurt: Veiledning steg for steg til jobbsiden (#31): ta jobb og si opp i JobService, endepunktene i GameController, tester med Moq og jobbsiden i React.
Hva ble brukt: Claude foreslo koden for JobEligibility, TakeJobAsync, QuitJobAsync, endepunktene, de fem nye testene og JobsPage, og forklarte hver del. Jeg la den inn steg for steg, og Claude sjekket filene underveis.
Verifisering: dotnet build ga 0 advarsler, og dotnet test ga 39 av 39 bestått. Claude testet endepunktene mot API-et (401, 200, 409 for låst jobb og for si opp uten jobb, 204 og 404) og jobbsiden i nettleseren: ta jobb, si opp og mobilbredde.
```
### Ingvald
```
Dato: 29-10-2026
Verktøy brukt: Chat-GPT/ Sikt-KI-chat
Hva ble spurt: Hjelp meg å gjøre ferdig rapportmal
Hva ble brukt: Forsalg til markdown oppsett osv.
Verifisering: Så greit ut.

Dato: 10-11-2026
Verktøy brukt: Claude
Hva ble spurt: Hjelp til felles design i React (#119): valg av CSS-løsning, felles farger og avstander, komponenter for lasting, feil og tom liste, toast for tilbakemelding, skjemafelt med feilmelding ved feltet (også fra ProblemDetails), 404-side og en meny som fungerer på mobilbredde. Jeg spurte også om rettelser da lint og TypeScript ga feil.
Hva ble brukt: Forslag til index.css med variabler, StateViews, FormField, ToastProvider/useToast, fieldErrorsFrom og eksempelsidene JobsPage og LoginPage. Jeg la filene inn selv og rettet feil underveis (feil import fra react-router-dom, manglende id i FormField, klassenavn som ikke stemte med CSS-en, feil rute og feltnavn mot API-et). Claude foreslo menyen med like brede knapper på mobil og rettelsen for lintregelen set-state-in-effect og for FormEvent (SubmitEvent).
Verifisering: Kjørte npm run lint og npm run build. Sjekket siden på 375 px i DevTools. Sammenlignet feltnavnene i LoginPage med LoginDto og ruten med AuthController.

Dato: 13 & 27-11-2026
Verktøy brukt: Claude
Hva ble spurt: Hjelp til å skrive kapittel 4 i rapporten (databasestruktur og datatilgang, #41): følge word-malen.
Hva ble brukt: Claude skrev utkast som jeg oversatte til engelsk. 
Verifisering: sjekket kode-referansene i prosjektet og tok direkte screenshot derfra.

Dato:
Verktøy brukt: Claude/ Chat-GPT/ Sikt-KI-chat/ osv.
Hva ble spurt:  
Hva ble brukt:
Verifisering:
```