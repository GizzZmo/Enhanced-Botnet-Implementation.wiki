Dette er en utmerket forespørsel. Basert på analysen av "Enhanced-Botnet-Implementation"-repositoriet, er det viktig å illustrere hvordan en bot i *just denne* arkitekturen fungerer, ettersom den skiller seg fra enkel "skadevare" ved å bruke robuste sikkerhetsprinsipper.

Her er en teknisk illustrasjon av livssyklusen til en bot-klient som kobler seg til den forbedrede C&C-serveren.

### Illustrasjon: Livssyklusen til en "Enhanced" Bot

Diagrammet nedenfor viser flyten fra boten starter opp, gjennom den sikre registreringsfasen, og inn i den kontinuerlige kommando-løkken (The Command Loop).

* **B (Bot Client):** Klient-skriptet som kjører på den infiserte maskinen (eller i vårt tilfelle, en Docker-container).
* **N (Untrusted Network):** Internett eller nettverket imellom, hvor data kan avlyttes.
* **S (C&C Server):** Den asynkrone serveren (Python-koden du analyserte).

```mermaid
sequenceDiagram
    autonumber
    participant B as Bot (Client)
    participant N as Untrusted Network (TCP)
    participant S as C&C Server (Async Controller)

    Note over B, S: FASE 1: Initialisering & Sikker Registrering

    B->>B: 1. Start: Last inn konfigurasjon & AES-nøkkel (fra miljøvariabel)
    B->>N: 2. Opprett TCP-tilkobling (Handshake)
    N->>S: 3. Innkommende tilkobling akseptert (AsyncIO)

    B->>B: 4. Samle Metadata (OS, Unik ID, Versjon)
    B->>B: 5. KRYPTER Metadata (AES-256-CBC + Tilfeldig IV)
    B->>N: 6. Send "REGISTER" pakke (Kryptert blob)
    N->>S: Mottar data...
    S->>S: 7. DEKRYPTER pakke & Valider innhold
    S->>S: 8. Lagre i BotTracker (O(1) Hash Map)

    Note over B, S: FASE 2: Den Asynkrone Kommando-løkken

    loop Venter på instruksjoner (Non-blocking)
        S->>S: 9. Operatør sender kommando (f.eks. "ping")
        S->>S: 10. KRYPTER Kommando (Ny IV genereres)
        S->>N: 11. Send kryptert kommando over nettverket
        N->>B: Mottar data...

        rect rgb(245, 245, 255)
            Note right of B: Sikker Behandlingsgrense
            B->>B: 12. DEKRYPTER data (Bruker delt AES-nøkkel)
            B->>B: 13. Valider kommando (Input Sanitization)
            B->>B: 14. UTFØR handling (Execute)
            B->>B: 15. KRYPTER resultatet/output
        end

        B->>N: 16. Send kryptert resultat tilbake
        N->>S: Mottar resultat...
        S->>S: 17. DEKRYPTER resultat & Vis i Dashboard
    end

```

---

### Detaljert Forklaring av Trinnene

Her er hva som faktisk skjer i koden i de ulike fasene vist i diagrammet:

#### FASE 1: Initialisering & Sikker Registrering (Trinn 1-8)

Det kritiske her er at boten **aldri** sender informasjon i klartekst.

1. **Laste Nøkler (Trinn 1):** Før boten gjør noe som helst, må den vite *hvordan* den skal kommunisere sikkert. Den laster inn den delte hemmeligheten (AES-256 nøkkelen). I dette prosjektet ligger den ikke hardkodet i filen, men hentes sikkert fra miljøvariabler.
2. **Tilkobling (Trinn 2-3):** En standard TCP-tilkobling opprettes. Serveren bruker `asyncio` for å akseptere denne tilkoblingen uten å blokkere andre roboter.
3. **Det Første Håndtrykket (Trinn 4-6):** Boten sier ikke bare "Hei, jeg er her". Den samler informasjon om seg selv (f.eks. "Jeg er en Linux-maskin, ID: bot_xyz"). Den bruker `SecureEncryption`-klassen (fra `utils.py`) til å pakke dette inn i en ugjennomtrengelig AES-boks før den sendes over linjen.
4. **Registrering på Server (Trinn 7-8):** Serveren mottar den krypterte boksen. Fordi serveren har den samme nøkkelen, kan den låse opp boksen, lese metadataene, og legge boten til i sin `BotTracker` (den raske ordboken vi diskuterte tidligere).

#### FASE 2: Den Asynkrone Kommando-løkken (Trinn 9-17)

Dette er "hvilepulsen" til botnet-et.

1. **Serveren Initierer (Trinn 9-11):** Når administratoren klikker på en knapp i dashbordet (f.eks. "Sjekk status"), tar serveren denne kommandoen, krypterer den med en *ny, tilfeldig Initialization Vector (IV)*, og sender den.
* *Hvorfor ny IV?* Hvis serveren sender "ping" to ganger, vil den krypterte dataen se helt forskjellig ut begge gangene. Dette hindrer nettverksovervåkere i å gjenkjenne mønstre.


2. **Botens "Sikre Grense" (Trinn 12-15):** Dette er det viktigste området (markert i blått). Data fra nettverket anses som "skittent" inntil det er dekryptert og validert.
* Boten dekrypterer kommandoen.
* Den kjører `InputValidator` for å sikre at kommandoen ikke er skadelig for selve bot-klienten (f.eks. hindre buffer overflow).
* Den utfører handlingen.


3. **Retur av Data (Trinn 15-17):** Resultatet av handlingen (f.eks. "Status: OK, Uptime: 5 days") blir umiddelbart kryptert igjen før det sendes tilbake til serveren for dekryptering og visning.