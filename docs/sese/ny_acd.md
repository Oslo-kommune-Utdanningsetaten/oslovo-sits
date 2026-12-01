# Registrere søknad

Før du kan registrere en søknad må personen være registrert i QED etter [rutine for registrering av nytt individ](ny_person.md){.glightbox}

## Lage søknad i QAS

1. Kopier ESD-nummer fra QED.

2. Gå til skjermbildet *QAS* [![bilde](../assets/images/gallery.svg){width="15"}](../assets/images/meny_skjermbilde.webp){.glightbox}

3. Lim inn ESD-nummer i *Søker ID* og trykk **TAB**.

4. Fyll inn *Innsøking* avhengig av hva personen søker om.

    | Innsøking | Type opplæring |
    | --- | --- |
    | NORSK | Norsk |
    | SAMFO | Samfunnskunnskap |
    | NGSK | Grunnskole/forberedende voksenopplæring eller realkompetansevurdering |

5. Trykk **TAB** og klikk *Generate*.

    ??? question "Personen søker både norsk og samfunnskunnskap"

        Lag først søknaden for NORSK.

        Klikk deretter *Clear Course* ⇒ *Clear Current*.

        Skriv SAMFO i *Innsøking*, trykk **TAB** og klikk *Generate* ⇒ *Yes*.

6. Klikk på *ACD*-knappen og kontroller at det ligger riktig STU-nummer, navn og fødselsdato på søknaden. [![bilde](../assets/images/gallery.svg){width="15"}](../assets/images/tmp.webp){.glightbox}

    ??? warning "Navn og fødselsdato mangler i ACD"

        STU og ESD er ikke knyttet sammen.

        Meld fra til SITS-ansvarlig med ESD-nummer, STU-nummer, navn og fødselsnummer slik at feilregistreringen kan slettes.

        Vent med å registrere personen på nytt til feilregistreringen er slettet.

        Det kan også hende at fødselsnummer, DUF-nummer og statsborgerskap har havnet på DUMMY-STU 0300354.

        1. Gå til STU og filtrer på personens fødselsnummer.
        2. Kontroller om fødselsnummeret ligger på DUMMY-STU 0300354.
        3. Slett i så fall fødselsnummeret fra DUMMY-STU og lagre.

        Slett også gjerne DUF-nummeret fra DUMMY-STU slik at denne ikke kommer opp ved søk på DUF-nummer.

        Det er viktig at fødselsnummeret er fjernet før personen registreres på nytt.

    ??? warning "Personen er registrert i SITS fra før"

        Hvis feilen skyldes at personen allerede er registrert i SITS, kan du bruke det gamle STU-nummeret for å lage en søknad.

        Meld fra til SITS-ansvarlig slik at dobbeltregistreringen slettes. Oppgi navn, fødselsdato og evt. ESD-nummer. Det er ikke tilstrekkelig å oppgi bare STU-nummeret til feilregistreringen.

## Kontrollere eksisterende søknader

1. Kopier STU-nummeret fra ACD og lukk skjermbildet dersom du åpnet det fra QAS.

2. Åpne ACD som eget skjermbilde.

3. Lim inn STU-nummeret i *Søker ID* og trykk **F5**.

4. Se gjennom alle søknadene til personen.

    Hvis det allerede finnes en nylig registrert og ubehandlet søknad om samme type opplæring fra samme skoleår, kan denne brukes videre.

    ??? warning "Jeg har laget en søknad for mye"

        Sett den overflødige søknaden til trukket.

        | Felt | Verdi |
        | --- | --- |
        | CAP status | ST |
        | Kval status | TR |
        | Avgjørelse | T |
        | Svar | N |

        Lagre.

        Be SITS-ansvarlig om å slette den overflødige søknaden. Se [sletting av overflødig ACD](overfør.md#slette-overflodig-acd){.glightbox}

        Hvis søknaden ikke settes til trukket vil den telle med i søknadsstatistikken.

    ??? warning "Personen ønsker en annen type opplæring enn det som står i Innsøking"

        Ikke bruk en NORSK-søknad til å registrere søknad om grunnskole, eller en NGSK-søknad til å registrere søknad om norskopplæring.

        Sett søknaden som ikke skal brukes til trukket og lag en ny søknad med riktig *Innsøking*.

## Forhåndsregistrere søknad

Når en person har bestilt time til en inntakssamtale, kan søknaden fylles ut så langt som mulig før samtalen.

1. Fyll inn *Program* og *Rett N/SF/GS* etter beskrivelsen under.

2. Hvis *Program* er NNIR, fyll også inn *NIR-lov*.

3. Sett følgende verdier som tegn på at søknaden ikke er ferdigbehandlet.

    | Felt | Verdi |
    | --- | --- |
    | Kval status | DK |
    | Avgjørelse | B |
    | Svar | J |

4. Skriv en merknad i feltet *ACD* om at søknaden er forhåndsregistrert.

    Skriv evt. dato for avtalt inntakssamtale eller at søker har fått informasjon om kurstilbud og priser.

5. Lagre.

    ??? warning "Søkers rettighet er uavklart"

        Sett *Rett N/SF/GS* til UA og skriv en merknad i feltet *ACD* om hva som er uavklart.

    ??? warning "Ikke fyll inn søknadsdato ved forhåndsregistrering"

        Alle søknader med søknadsdato telles med i søknadsstatistikken.

        Søknadsdato fylles først ut når personen har bestemt seg for å søke.

## Fylle ut program og rettighet

[Filtrer frem søknaden](../felles/guide.md#filtrere-i-sits) i skjermbildet *ACD* [![bilde](../assets/images/gallery.svg){width="15"}](../assets/images/meny_skjermbilde.webp){.glightbox}

=== "Norsk"

    **Deltakere med NIR-rettighet i Oslo**

    Sett *Program* til NNIR og fyll inn *Rett N/SF/GS* iht. NIR.

    | Rett N/SF/GS | Forklaring |
    | --- | --- |
    | ASYL | Asylsøker |
    | ASYL42 | Asylsøker med tilrettelagt opplæring |
    | REPL | Rett og plikt |
    | REPL42 | Rett og plikt med tilrettelagt opplæring |
    | PLIKT | Plikt |
    | PLIKT42 | Plikt med tilrettelagt opplæring |
    | RETT | Rett |
    | RETT42 | Rett med tilrettelagt opplæring |

    Kodene som slutter på 42 brukes når opplæringen må tilrettelegges som spesialundervisning.

    Fyll også inn *NIR-lov*.

    | NIR-lov | Lovverk |
    | --- | --- |
    | 03 | Introduksjonsloven |
    | 21 | Integreringsloven |

    Se også [rutine for behandling av asyl-deltakere](../norsk/asyl.md){.glightbox} og [rutine for kollektiv beskyttelse](../norsk/ukraina.md){.glightbox}

    RETT og RETT42 er i utgangspunktet gått ut av bruk for introduksjonsloven, men kan fortsatt være aktuelt for deltakere som har fått utsatt start.

    **Deltakere uten NIR-rettighet i Oslo**

    Sett *Program* til NBET.

    | Rett N/SF/GS | Forklaring |
    | --- | --- |
    | BETAL | Deltaker skal betale for opplæringen |
    | KOMM | En annen kommune betaler for opplæringen |
    | URETT | Deltaker har ikke rett eller plikt, men får likevel gratis opplæring |

    ??? question "Søker har rett og plikt i en annen kommune"

        KOMM brukes når hjemkommunen ønsker å betale for opplæring i Oslo.

        Det må foreligge en avtale med hjemkommunen om betaling og rapportering av deltatte timer og fravær.

        Hjemkommunen registrerer vedtak og timer i NIR.

=== "Samfunnskunnskap"

    **Deltakere med NIR-rettighet i Oslo**

    Sett *Program* til NNIR og fyll inn *NIR-lov*.

    | Rett N/SF/GS |
    | --- |
    | ASYL |
    | ASYL42 |
    | REPL |
    | REPL42 |
    | PLIKT |
    | PLIKT42 |

    RETT og RETT42 brukes ikke på SAMFO-søknader.

    ??? warning "Deltaker har kollektiv beskyttelse"

        Deltakere med rett til språkopplæring iht. midlertidig kapittel 6A har verken rett eller plikt til samfunnskunnskap.

        De som får et gratis tilbud om samfunnskunnskap registreres med NBET/URETT og blank *NIR-lov*.

        Søknaden lages av SAMFO-avdelingen. Norskinntaket skal ikke lage SAMFO-søknad for disse deltakerne.

        Se [rutine for kollektiv beskyttelse](../norsk/ukraina.md){.glightbox}

    **Deltakere uten NIR-rettighet i Oslo**

    Personer som kan få samfunnskunnskap mot betaling registreres med NBET/BETAL.

    Disse skal ikke få vedtak om opplæring og har ikke krav på et tilbud. De kan tas inn dersom det er ledig plass.

    Hjemkommuner som kjøper opplæring i samfunnskunnskap til egne deltakere med rett og plikt registreres med NBET/KOMM.

=== "Grunnskole/FVO"

    Sett *Program* til NGSK.

    | Rett N/SF/GS | Forklaring |
    | --- | --- |
    | URETT | Søker til ordinær grunnskoleopplæring eller realkompetansevurdering |
    | 4A1 | Ungdom som skal fullføre 10. klasse på Skullerud |
    | BETAL | FVO som tiltak i regi av NAV |

    ??? question "Personen søker realkompetansevurdering"

        Sett *Søker type (GS/VGS)* i ACD UDF1 til REAL. [![bilde](../assets/images/gallery.svg){width="15"}](../assets/images/tmp.webp){.glightbox}

        Koden overføres til feltet *Aktiv type* i SPR.

    ??? warning "Ikke bruk SOK OPPL i ACD UDF1"

        Denne koden brukes bare for søknader til videregående opplæring.

        Brukes den for søknader til norsk eller grunnskole vil den overføres til *Aktiv type* i SPR. Det kan også føre til manglende tekst i grunnskolevedtaket.

??? question "Søker har PLIKT i en annen kommune"

    Oslo VO kan tilby opplæring mot betaling.

    Registrer søknaden med NBET/BETAL og blank *NIR-lov*.

    Oslo VO kan ikke registrere timene i NIR, men kan gi deltaker en bekreftelse på gjennomført opplæring.

    For deltakere iht. integreringsloven er det bare hjemkommunen som kan innvilge permisjoner som utvider fristene.

### Personer som kun ønsker samfunnskunnskap

For personer som er bosatt i Oslo må det vurderes om det fortsatt er mulig å fatte vedtak i NIR.

=== "Introduksjonsloven"

    Deltakere har rett og plikt eller bare plikt til 50 timer samfunnskunnskap.

    For deltakere med rett og plikt gjelder en 3-årsfrist for gratis opplæring. Oslo VO håndhever betaling etter 3-årsfristen dersom deltaker ikke har påbegynt opplæringen og har fått ett eller flere reelle tilbud uten å begynne eller fullføre.

    Personer som flytter til Oslo etter utgått 3-årsfrist uten å ha fullført samfunnskunnskap i tidligere hjemkommune, behandles som PLIKT.

    Retten til gratis opplæring opphører senest etter 5 år.

    Plikten beholdes til opplæringen er gjennomført, deltaker har fått fritak eller deltaker fyller 67 år.

=== "Integreringsloven"

    Deltakere har rett og plikt eller bare plikt til 50 eller 75 timer samfunnskunnskap.

    Fristen for gjennomføring av samfunnskunnskap er ett år med evt. tillegg av godkjente permisjoner.

    Oslo VO gir gratis opplæring til deltakere med rett og plikt i inntil 3 år, med evt. tillegg av godkjente permisjoner, så lenge kommunen kan få eller har fått tilskudd for opplæringen.

    | Situasjon i NIR | Program og rettighet |
    | --- | --- |
    | SF-frist ikke utgått eller foreløpig ukjent | NNIR/REPL eller NNIR/PLIKT |
    | SF-frist utgått, norskopplæringen ikke avsluttet | NNIR/REPL eller NNIR/PLIKT |
    | SF-frist utgått og norskopplæringen avsluttet | NBET/BETAL |

    Hvis både norskopplæringen og samfunnskunnskapsopplæringen er avsluttet i NIR, kan det ikke lenger fattes vedtak.

    En person som flytter til Oslo etter at begge fagene er avsluttet i NIR, kan derfor ikke få gratis opplæring på grunnlag av den tidligere NIR-rettigheten.

    ??? warning "Deltaker har ennå ikke fått beregnet fristene i NIR"

        For deltakere med REPL som skal få beregnet fristene fra oppstart i opplæring, vil også oppstart i samfunnskunnskap sette i gang norskfristen.

        Informer søker om dette.

        Hvis personen også ønsker norskopplæring og ikke ønsker at samfunnskunnskap skal sette i gang norskfristen, bør personen søke norskopplæring og starte med denne først.

Se [registrering av kartlegging og NIR-data](ny_kart.md){.glightbox} og [vedtak for personer som kun ønsker samfunnskunnskap](vedtak.md#vedtak-om-kun-samfunnskunnskap){.glightbox}

## Fylle ut VO-senter

=== "Norsk"

    | VO-senter | Forklaring |
    | --- | --- |
    | ROS | Rosenhof |
    | SKU | Skullerud |
    | SME | Helsfyr |
    | SOV | Ungdomstilbud |

    Tilrettelagt norskopplæring må avtales med Nydalen (ASE) eller Skullerud (SKU).

    Nydalen ivaretar synshemmede og Skullerud hørselshemmede. Andre deltakere med behov for tilrettelagt opplæring fordeles mellom skolene etter bostedsadresse.

    Avklar med fagkonsulent for spesialundervisning om det også skal lages en SU-søknad.

    Norsksøknaden brukes bare videre for søkere som er i NIR. NBET-søknader overføres ikke i disse tilfellene.

=== "Samfunnskunnskap"

    Sett *VO-senter* til SER.

=== "Grunnskole/FVO"

    | Søker | VO-senter |
    | --- | --- |
    | Ordinær søker | ROS, SKU eller SME |
    | Skole ikke avklart | SER |
    | Realkompetansevurdering | SME |
    | Ungdom som skal fullføre 10. klasse | SKU |
    | FVO som NAV-tiltak | ROS |

    Endre VO-senter fra SER når søker har bestemt seg for en skole.

## Fylle ut søknadsdato og ønsker

1. Fyll inn *Søknadsdato* når det er avklart at personen ønsker å søke.

    Dobbeltklikk i feltet for å legge inn dagens dato.

    ??? question "Hvilken dato skal brukes ved skriftlig søknad?"

        Hvis søknaden i ACD opprettes på bakgrunn av en skriftlig og signert søknad, brukes datoen søknaden kom inn i WebSak.

    ??? question "Personen ønsker ikke å søke likevel"

        Skriv en merknad i *ACD* og la *Søknadsdato* stå tom. Søknaden kan evt. settes til trukket.

2. Fyll inn *Ønsket start*.

    Hvis opplæringen har inntaksperioder:

    * Søker ønsker å starte så snart som mulig i pågående inntaksperiode: Dagens dato.
    * Inntaksperioden er over: Første dato i neste inntaksperiode.
    * Søker ønsker senere oppstart: Første dato i ønsket inntaksperiode.

    Hvis det ikke er inntaksperioder, bruk søknadsdatoen dersom søker vil starte så snart som mulig. Bruk ellers første mulige startdato.

3. Fyll inn søkers førstevalg i *VO-senter*.

    Evt. andrevalg registreres i *Skoleprioritet* i ACD UDF2.

4. Fyll inn søkers ønsker om undervisningstid og omfang.

    === "Norsk"

        | Kode | Forklaring |
        | --- | --- |
        | ND | Dagtid |
        | NK | Kveldstid |
        | NDK | Dagtid eller kveldstid |
        | NNT | Timeplanlagt nettundervisning på Teams |
        | NNH | Hybridkurs |
        | NNE | E-læring, 5 timer pr. uke |

        Registrer det videste tidsønsket som er mulig for søker foran i ACD.

        Mer spesifikke ønsker registreres i UDF3.

        Registrer bare et bestemt tidspunkt eller antall timer foran i ACD dersom søker ikke kan ta imot et annet tilbud, f.eks. pga. jobb eller krav om fulltidsopplæring fra NAV eller introduksjonsprogram.

    === "Samfunnskunnskap"

        Behold IN hvis søker ikke har mulighet til å velge mellom ulike tilbud.

        ND eller NK kan brukes for språk som tilbys flere ganger i skoleåret både på dagtid og kveldstid.

        Se Kurstorget for hvilke tilbud som finnes.

    === "Grunnskole/FVO"

        Bruk ND eller NK, evt. NDK hvis begge passer.

5. For samfunnskunnskap, fyll inn ønsket undervisningsspråk i feltet *SAMFO*.

    Vanlige undervisningsspråk er kodet med de fire første bokstavene i språket.

    Sjeldnere språk, alternative undervisningsspråk og andre relevante beskjeder skrives i feltet *SPR*.

6. Lagre.

## Registrere samarbeid med NAV eller bydel

??? question "NAV vurderer å betale for norskopplæringen"

    Fyll inn følgende i ACD:

    * UDF4: Antall måneder fagkonsulenten anbefaler at NAV kjøper opplæring for.
    * SPR: Saksbehandler i NAV med kontaktinformasjon.

    Se også [rutine for NAV-betaling](../norsk/nav_betaling.md){.glightbox}

??? question "NAV skal betale for samfunnskunnskap"

    Skriv navn og kontaktinformasjon til saksbehandler i NAV i feltet *SPR* i ACD.

??? question "Deltaker er i introduksjonsprogram"

    Skriv navn og kontaktinformasjon til programoppfølger i bydelen i feltet *SPR* i ACD.

## Skrive merknader på søknaden

| Felt | Hva skal stå her? |
| --- | --- |
| ACD | Interne beskjeder på Servicesenteret, f.eks. timeavtaler og uavklarte rettigheter |
| SPR | Informasjon som skal videre til skolen, f.eks. permisjon, NIR-sak og kontaktinformasjon til NAV eller bydel |

Det som skrives i feltet *SPR* overføres til merknadsfeltet i SPR når søknaden overføres.

Avslutt gjerne merknadene med initialer og dato.

## Kontrollere personalia og rettighet i STU

1. [Filtrer frem deltaker](../felles/guide.md#filtrere-i-sits) i skjermbildet *STU*.

2. Klikk på *UDF*-knappen og fyll inn statsborgerskap og språk i UDF1-UDF4.

    Kontroller om statsborgerskap fortsatt stemmer for deltakere som er registrert fra før.

3. Kontroller og oppdater kontaktinformasjon sammen med søker.

    Se [rutine for endring av personalia](../felles/personalia.md){.glightbox}

    ??? tip "Kontrollere at e-postadressen fungerer"

        Generer *EPOST* fra STU via *Current* ⇒ *Generate Letter* og velg *Send email*.

        Hvis du får beskjed om at e-posten ikke kan leveres, kontroller og korriger e-postadressen.

4. Fyll inn *Rettigheter* i STU.

    ??? warning "Søker har ulik rettighet til norsk og samfunnskunnskap"

        Rettighet i STU skal følge norskopplæring eller grunnskole dersom personen er aktiv eller søker slik opplæring.

        Hvis personen kun søker samfunnskunnskap, kan rettigheten til samfunnskunnskap brukes.

5. Fyll inn *Tiltak* og evt. opplysninger om bydel og betalingsinstans.

    | Tiltak | Andre felt som fylles ut |
    | --- | --- |
    | IN | Bydel (DSF) |
    | NAV | Betalingsinstans |

6. Legg evt. inn navn, relasjon og kontaktinformasjon til pårørende.

7. Lagre.

8. Gå videre til [registrering av kartlegging](ny_kart.md){.glightbox}

## Lage søknadsbekreftelse

Kontroller at opplysningene i ACD, STU og SAD er riktige før du genererer søknadsbekreftelsen.

=== "Norsk"

    1. Filtrer frem norsksøknaden i ACD.

    2. Generer ett av følgende brev.

        | Brev | Forklaring |
        | --- | --- |
        | NSER ENDSOK | Bekreftelse på søknad om norskopplæring |
        | NSER ENDSOKE | Søknadsbekreftelse på engelsk |
        | NSER MIDSOK | Søknadsbekreftelse med oppfordring til å ta test |

        Generering gjøres etter [rutine for generering av brev](../felles/guide_pdf.md){.glightbox}

=== "Grunnskole/FVO"

    1. Filtrer frem NGSK-søknaden i ACD.

    2. Generer ett av følgende brev.

        | Brev | Forklaring |
        | --- | --- |
        | GSER MOTSOK | Bekreftelse på mottatt søknad |
        | GSER ENDSOK | Søknadsbekreftelse |
        | GSER MOTSKI | Søknadsbekreftelse med anbefaling om å fullføre plikttimene i norsk før grunnskole |
        | GSER MIDSOK | Søknadsbekreftelse med oppfordring til å ta test |

        GSER MOTSOK brukes vanligvis ved søknad om grunnskole.

        ??? question "Personen søker realkompetansevurdering"

            Det finnes ikke et eget brev for bekreftelse på søknad om realkompetansevurdering i SITS.

            Lag ved behov søknadsbekreftelse i WebSak.

=== "Kun samfunnskunnskap"

    **Introduksjonsloven**

    Generer [*NOVO FORSKN*](../felles/guide_pdf.md){.glightbox} fra STU.

    Kontroller at rettigheten i STU og evt. 3-årsfrist i SAD er riktig før brevet genereres.

    **Integreringsloven**

    Generer [*NSER SAMSKN*](../felles/guide_pdf.md){.glightbox} fra STU.

    ??? quote "Brukerinput for **NSER SAMSKN**"

        | Boks | Verdi | Forklaring |
        | --- | --- | --- |
        | 1 | A | Søknadsdato fra ACD |
        | | D | Dagens dato |
        | | ddmmyyyy | Annen søknadsdato |
        | 2 | J/N | Om norskopplæringen er avsluttet iht. NIR. Fylles ut for REPL/PLIKT i Oslo. |

        Brevet beregner rettigheten til samfunnskunnskap på grunnlag av data i SAD og om det fortsatt kan fattes vedtak i NIR.

    NSER SAMSKN kan også brukes for personer som skal betale for opplæringen, f.eks. personer med kollektiv beskyttelse som får tilbud mot betaling, eller deltakere med plikt i en annen kommune.

    ??? warning "Deltaker har kollektiv beskyttelse og får gratis samfunnskunnskap"

        Generer [*NSER SAMSOK*](../felles/guide_pdf.md){.glightbox} fra ACD.

        Se [rutine for kollektiv beskyttelse](../norsk/ukraina.md){.glightbox}

    ??? warning "En annen kommune kjøper samfunnskunnskap til deltaker"

        For deltakere med NBET/KOMM brukes ikke disse søknadsbekreftelsene. Det er hjemkommunen som søker på vegne av deltaker.

Søknadsbekreftelser arkiveres automatisk i WebSak og sendes derfra til deltaker.

Hvis NAV vurderer å betale for norskopplæringen, kan det sendes en kopi fra WebSak til NAV.

Gå videre til [rutine for å fatte vedtak](vedtak.md){.glightbox} eller [overføring av søknad](overfør.md){.glightbox}