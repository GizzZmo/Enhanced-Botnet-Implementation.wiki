Det detaljerte sekvensdiagrammet illustrerer en sikker tilkoblings- og registreringsprosess for boten, etterfulgt av en kontinuerlig kommando-løkke.
Her er en spesifisert, trinnvis beskrivelse basert på diagrammet:
FASE 1: Innledende registrering
Bot Client (BC) starter: Boten starter opp på den infiserte maskinen.
BC sender connect(): BC initierer en tilkobling til C&C-serveren (S) over det usikre nettverket (N).
Svar fra S: Svar mottas, noe som bekrefter tilkoblingen.
BC sender Open TCP/TLS channel: En sikker kommunikasjonskanal (antagelig TLS) opprettes over N.
Svar fra S (Bekreftelse): Serveren bekrefter opprettelsen av den sikre kanalen.
BC genererer og sender anon_id: Boten genererer en anonym ID (f.eks. en UUID) og sender den til S.
S sender ACK(anon_id): Serveren bekrefter mottak av ID-en.
BC sender register(anon_id): Boten sender en formell registreringsforespørsel med den anonyme ID-en.
S validerer ID og oppretter sesjonsnøkkel: Serveren validerer ID-en og genererer en unik, tidsbegrenset sesjonsnøkkel.
S sender session_key: Sesjonsnøkkelen sendes tilbake til BC.
BC lagrer session_key: Boten lagrer nøkkelen lokalt.
FASE 2: Den asynkrone kommando-løkken (The Command Loop)
Loop initieres: En uendelig løkke (loop [hvert 30. sekund]) starter for periodisk kommunikasjon.
BC venter: Boten venter en angitt tid (30 sekunder).
BC sender poll(session_key): Boten "poller" (spør etter) nye kommandoer fra S ved hjelp av sin gyldige sesjonsnøkkel.
S validerer nøkkel: Serveren sjekker om sesjonsnøkkelen er gyldig og ikke utløpt.
S svarer med kommando(er) eller no_op:
Hvis det er nye kommandoer, sendes disse tilbake til BC.
Hvis ingen kommandoer er klare, sendes en no_op (ingen operasjon) tilbake.
BC behandler svar: Boten mottar og behandler kommandoene eller no_open.
Sjekk for utløp/feil: Internt sjekker boten også om nøkkelen har utløpt, noe som vil kreve re-registrering (tilbake til FASE 1).
Denne syklusen fortsetter så lenge boten er aktiv og kan kommunisere med serveren.
Vil du ha mer informasjon om hvordan sikkerhetsprinsippene som brukes i denne arkitekturen forhindrer avlytting eller hvordan man implementerer Mermaid-syntaks for slike diagrammer?