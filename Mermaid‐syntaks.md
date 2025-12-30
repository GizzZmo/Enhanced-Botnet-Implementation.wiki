Mermaid-syntaks er et tekstbasert markeringsspråk som brukes til å generere diagrammer dynamisk fra kode, ofte innebygd i Markdown-filer. Hvert diagram starter med en erklæring av diagramtypen (f.eks. flowchart eller sequenceDiagram), etterfulgt av definisjoner av noder, koblinger og retning. 
Fordi kunstig generell intelligens (AGI) i 2026 forventes å fungere gjennom samarbeidende økosystemer av spesialiserte AI-agenter snarere enn en enkelt monolittisk modell, kan vi bruke Mermaid sekvensdiagrammer for å illustrere samhandlingen. 
Nedenfor er et eksempel på Mermaid-syntaks og hvordan den kan brukes til å illustrere en forenklet arbeidsflyt for en AGI-agent som planlegger en reise:
Eksempel på Mermaid-syntaks for AGI-arbeidsflyt
mermaid
sequenceDiagram
    participant Human as Menneskebruker
    participant AGI_Plan as AGI Planleggingskjerne
    participant Agent_Travel as Reisebyrå-AI
    participant Agent_Finance as Finans-AI
    participant DB as Global Kunnskapsdatabase

    Human->>AGI_Plan: Forespørsel: "Planlegg en 5-dagers tur til Tokyo i mars 2026."

    note right of AGI_Plan: AGI tolker intensjon og delegerer oppgaver.

    AGI_Plan->>Agent_Travel: Forespørsel om fly- og hotellforslag (mars 2026).
    Agent_Travel->>DB: Søk etter flyreiser og overnatting.
    DB-->>Agent_Travel: Resultatsett (priser, tilgjengelighet).
    Agent_Travel-->>AGI_Plan: Rådata forslag.

    AGI_Plan->>Agent_Finance: Forespørsel om budsjettgodkjenning.
    Agent_Finance-->>AGI_Plan: Godkjent budsjett: 30 000 NOK.

    AGI_Plan->>AGI_Plan: Tverrfaglig resonnering (match forslag mot budsjett).
    AGI_Plan-->>Human: **Forslag:** Fly (12k), Hotell (8k). Totalt 20k NOK. Godkjenn?
Vær forsiktig når du bruker koden

Forklaring av syntaks
sequenceDiagram: Definerer diagramtypen.
participant X as Y: Definerer aktører (noder) og gir dem lesbare navn.
->>: Representerer en asynkron melding eller en pil med åpen tupp.
-->>: Representerer et svar eller returmelding.
note (left|right|over) of X: Tekst: Legger til kommentarer for å forklare prosesser internt i systemet. 
I praksis i 2026 vil AGI-systemer fungere som dette økosystemet, hvor den sentrale intelligensen koordinerer mange spesialiserte, autonome AI-agenter for å utføre komplekse, flertrinns oppgaver, lære av resultater og samhandle med mennesker som samarbeidspartnere. 
Vil du se et eksempel på en flytskjema-syntaks for Mermaid, eller kanskje hvordan man lager tidslinjediagrammer?