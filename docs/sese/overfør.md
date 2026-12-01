# Overføre søknad

Når en søknad er ferdigbehandlet på Servicesenteret skal den overføres slik at skolen kan behandle deltaker i SPR.

Ved overføring opprettes en ny SPR eller en eksisterende SPR oppdateres med data fra ACD og SAD.

Merknader i feltet *SPR* i ACD overføres til merknadsfeltet i SPR. Merknader i feltet *ACD* overføres ikke.

## Klargjøre søknad for overføring

1. [Filtrer frem søknaden](../felles/guide.md#filtrere-i-sits) i skjermbildet *ACD* [![bilde](../assets/images/gallery.svg){width="15"}](../assets/images/meny_skjermbilde.webp){.glightbox}

2. Kontroller at alle feltene er riktig utfylt.

    Se [rutine for registrering av søknad](ny_acd.md){.glightbox}

3. For norsksøknader, kontroller at *Studieløp* stemmer med kartleggingen i SAD.

    N2 er standard. Endre til N1 eller N3 dersom deltaker er kartlagt til spor 1 eller 3.

4. Fyll inn følgende verdier.

    | Felt | Verdi |
    | --- | --- |
    | Kval status | KV |
    | Avgjørelse | G |
    | Svar | J |

5. Lagre.

6. Gå til SPR og filtrer frem alle SPR deltaker har ved å skrive inn STU-nummer etterfulgt av ·*.

7. Kontroller om deltaker har SPR for samme type opplæring fra før.

    | Type opplæring | Kursnivå | Program |
    | --- | --- | --- |
    | Norsk | N | NNIR, NBET |
    | Samfunnskunnskap | SF | NNIR, NBET |
    | Grunnskole/FVO | N | NGSK |

    Det kan også finnes gamle norsk-SPR med program NOVE fra overgangsordningen som gikk ut i 2010.

8. Velg hvordan søknaden skal overføres etter beskrivelsen under.

## Overføre søknad

=== "Deltaker har ikke SPR for samme type opplæring"

    1. Gå til skjermbildet *ATR* [![bilde](../assets/images/gallery.svg){width="15"}](../assets/images/meny_skjermbilde.webp){.glightbox}

    2. Trykk **F12** og fyll inn STU-nummer i *Søker ID*.

    3. Trykk **F5**.

        Søknader med status SK er ikke overført.

        ??? warning "Deltaker har flere søknader"

            Kontroller at du ikke overfører søknader som ikke er ferdigbehandlet.

            Hvis alle søknadene som vises skal overføres, f.eks. en NORSK- og en SAMFO-søknad, kan disse overføres samtidig.

            Hvis ikke alle søknadene skal overføres:

            1. Klikk på søknaden som skal overføres.
            2. Trykk **F5** og velg *Retrieve*.
            3. Kontroller at bare den aktuelle søknaden vises.

    4. Klikk *Run Now* [![bilde](../assets/images/gallery.svg){width="15"}](../assets/images/tmp.webp){.glightbox}

    5. Kontroller meldingen nederst i skjermbildet.

        ??? warning "Some records not transferred"

            Trykk **Ctrl**+**M** for å åpne *Message buffer* og se hvorfor søknaden ikke ble overført.

    6. Gå tilbake til ACD og trykk **F5** ⇒ *Refresh*.

        Du kan også trykke **F12** og filtrere frem søknaden på nytt.

    7. Kontroller at *CAP status* er OF.

        Søknader som er overført med ATR har en rød merknad øverst i ACD. Flere av feltene er grået ut og kan ikke lenger endres.

=== "Deltaker har SPR med samme program og rettighet"

    1. Kontroller at *Program* og rettighet i SPR UDF1 stemmer med søknaden i ACD.

    2. Filtrer frem søknaden i ACD.

    3. Generer brev avhengig av type søknad.

        | Innsøking | Brev |
        | --- | --- |
        | NORSK | NSER OVERF |
        | SAMFO | NSER OVERF |
        | NGSK | GSER OVERF |

        Se [rutine for generering av brev](../felles/guide_pdf.md){.glightbox}

    4. Trykk **F5** ⇒ *Refresh*.

    5. Kontroller at *CAP status* er OF og *Avgjørelse* er O.

        Ved overføring med NSER OVERF eller GSER OVERF oppdateres en eksisterende SPR i stedet for at det opprettes en ny.

        Det kommer ikke en rød merknad øverst i ACD som ved overføring med ATR.

=== "Deltaker har SPR for samme type opplæring, men med annen rettighet"

    1. Lag en ny SPR med riktig program og rettighet etter [rutine for endring av rettighet](../felles/endre_rett.md){.glightbox}

    2. Overfør søknaden fra ACD med NSER OVERF eller GSER OVERF som beskrevet i forrige fane.

    ??? warning "Ikke endre rettigheten på en SPR som har vært i bruk"

        Hvis rettigheten endres direkte på eksisterende SPR, vil historikken bli feil.

        Da vil det ikke lenger være mulig å se hvor mange timer deltaker fikk gratis, hvor mange timer deltaker betalte for og hvem som evt. betalte for opplæringen.

## Kontrollere SPR etter overføring

1. [Filtrer frem deltaker](../felles/guide.md#filtrere-i-sits) i skjermbildet *SPR*.

2. Kontroller at opplysninger fra ACD og SAD er overført riktig.

    Kontroller bl.a. program, rettighet, VO-senter, studieløp, tid, søknadsdato, ønsket start, anbefalt opplæring og merknader.

    ??? warning "Det ligger opplysninger fra et gammelt tilbud i SPR"

        Ved gjenbruk av SPR eller opprettelse av ny SPR i e:Vision kan det ligge gamle verdier som må endres eller fjernes.

        Det kan f.eks. være lærer, avdeling, lokalisering, Gruppe SPR eller en gammel verdi for anbefalt opplæring.

        Gamle merknader skal som regel beholdes. Nye merknader legges foran.

    ??? warning "Studieløp har P eller F foran"

        SPR som ikke lenger skal sjekkes ved overføring av timer og fravær til NIR kan ha et annet studieløp enn aktive SPR.

        For norsk kan det f.eks. stå PN2 i stedet for N2. For samfunnskunnskap kan det stå FSAM.

        Kontroller studieløpet når en slik SPR skal brukes på nytt.

3. Oppdater *SPR status* avhengig av hvilken opplæring deltaker søker om.

    === "Norsk"

        | Status | Program/rettighet | Forklaring |
        | --- | --- | --- |
        | L1 | NNIR | Førstegangssøker |
        | L2 | NNIR | Har sluttet eller ikke møtt, med gyldig grunn |
        | L3 | NNIR | Har sluttet eller ikke møtt, uten gyldig grunn |
        | L5 | NBET | Betalingssøker |
        | L6 | NBET | Betalingssøker som har søkt flere ganger |
        | LN | NBET/BETAL eller NNIR/PLIKT | NAV vil betale for opplæringen |
        | LP | Deltaker med rett til permisjon | Søker inntak etter langtidspermisjon |
        | LA | Alle program | Aktiv på kurs, men søker tilbud på annet VO-senter |

        L3 brukes normalt bare av skolene, men kan også brukes på Servicesenteret hvis deltaker hadde L3 fra før.

        Registrer evt. *Tiltak*, f.eks. NAV.

        For deltakere som ønsker få uketimer, kontroller også UDF9 og UDFA.

        Se [rutine for deltakere som ønsker få uketimer](../norsk/få_uketimer.md){.glightbox}

    === "Samfunnskunnskap"

        | Status | Forklaring |
        | --- | --- |
        | SG | Førstegangssøker til samfunnskunnskap |
        | LS | Har fått tilbud, men ikke tatt imot dette |
        | LI | Ønsker ikke kurs og har derfor ikke oppgitt undervisningsspråk |

        SG settes automatisk ved overføring.

        LS settes av SAMFO-avdelingen når et tilbud ikke tas imot.

    === "Grunnskole/FVO"

        | Status | Forklaring |
        | --- | --- |
        | L1 | Førstegangssøker |
        | L2 | Har fått grunnskoletilbud tidligere og søker på nytt |

        Fjern evt. gamle testresultater i anbefalt opplæring dersom disse ikke lenger er aktuelle.

        ??? question "Deltaker skal fullføre 10. klasse på Skullerud"

            Skullerud kan allerede ha opprettet en SPR for deltaker.

            I så fall settes *CAP status* til OF og *Avgjørelse* til O manuelt i ACD når vedtaket er laget.

        ??? question "Deltaker søker FVO som tiltak i regi av NAV"

            For deltakere med NGSK/BETAL som er søkt inn til FVO som NAV-tiltak ved Rosenhof settes følgende verdier etter overføring.

            | Felt | Verdi |
            | --- | --- |
            | SPR status | LL |
            | Lokalisering | OS |
            | Aktiv type | FVO-NAV |

4. Lagre.

5. Kontroller feltet *Dato*.

    Lagring fører til at dette feltet oppdateres med dagens dato.

    Det skal stå datoen deltaker ønsker å starte opplæringen. Hvis deltaker ønsker en senere inntaksperiode, endre datoen til første dag i denne inntaksperioden og lagre på nytt.

6. Filtrer frem alle SPR deltaker har ved å skrive inn STU-nummer etterfulgt av ·* og trykke **F5**.

7. Kontroller at alle SPR har riktig status og at det ikke er opprettet flere SPR med samme program og rettighet.

    ??? warning "En tidligere SPR har fått status BR"

        Ved opprettelse av ny SPR i e:Vision blir SPR som ble kopiert fra satt til BR.

        Hvis dette ikke er riktig, endre status tilbake til det den var, f.eks. AP, SL, IM eller FF.

        Generer [*FOVO HISTOR*](../felles/guide_pdf.md){.glightbox} fra SPR hvis du er usikker på hva status var tidligere.

    ??? warning "Det er opprettet en SPR for mye"

        Meld fra til SITS-ansvarlig med en gang slik at den overflødige SPR kan slettes.

        Behold helst SPR med lavest løpenummer.

        Ikke la overflødige SPR bli liggende med status SG.

        Dersom det allerede ligger aktivitet på flere SPR med samme program og rettighet, må SITS Support kontaktes for evt. sammenslåing eller sletting.

## Registrere NIR-timer fra andre kommuner

For at antall deltatte og gjenstående timer skal bli riktig i SITS, må timer fra andre kommuner registreres i SPRS.

Dette er spesielt viktig for deltakere som har rett eller plikt til et bestemt antall timer.

1. Kontroller at søknaden er overført og at deltaker har riktig SPR.

2. Kontroller antall gjennomførte timer i NIR.

3. Hvis deltaker har vedtak fra andre kommuner som må registreres i SPD, se [rutine for registrering av vedtak fra andre kommuner](vedtak.md#vedtak-fra-andre-kommuner){.glightbox}

4. [Filtrer frem deltaker](../felles/guide.md#filtrere-i-sits) i skjermbildet *SPRS* [![bilde](../assets/images/gallery.svg){width="15"}](../assets/images/meny_skjermbilde.webp){.glightbox}

5. Klikk på dobbeltpila nederst til høyre i SPRS. [![bilde](../assets/images/gallery.svg){width="15"}](../assets/images/tmp.webp){.glightbox}

6. Skriv inn summen av deltatte timer fra andre kommuner i feltet *SATS/NIR/Utenbys timer*.

    For norskopplæring iht. introduksjonsloven summeres både timer fra førstevedtak og behovsprøvde vedtak.

    ??? warning "Deltaker har samfunnskunnskapstimer fra andre kommuner"

        Samfunnskunnskapstimer registreres på samfo-SPRS, ikke på norsk-SPRS.

        Dette gjelder deltakere som har påbegynt samfunnskunnskap i en annen kommune, men som fortsatt trenger flere timer.

7. Klikk *Apply* og lagre.

8. Skriv gjerne en merknad i SPR om hvor og hvor mange timer deltaker har gjennomført.

9. Generer [*SPRS*](../felles/guide_pdf.md){.glightbox} fra SPRS og klikk *Run*.

10. Trykk **F5** og kontroller *Deltatte timer*, *Planlagte timer* og *Gjenstående*.

    Gjenstående behovsprøvde norsktimer beregnes ut fra nyeste behovsprøvde vedtak fra Oslo.

??? question "Deltaker har norsktimer fra godkjent privat tilbyder"

    Dokumenterte timer fra en godkjent privat tilbyder kan gi grunnlag for behovsprøvd vedtak iht. introduksjonsloven selv om det ikke er registrert tilstrekkelig antall timer i NIR.

    Disse timene registreres separat fra utenbys NIR-timer i feltet *NO timer fra godkj. priv. tilb.* i SPRS.

    Skriv en merknad om timene og vedtaket både i SPR og SPD.

    Det kan være nødvendig å etterregistrere det behovsprøvde vedtaket i NIR når deltaker nærmer seg 550 norsktimer registrert i NIR.

## Registrere livsmestring og foreldreveiledning

For deltakere i introduksjonsprogram omfattet av integreringsloven bør faget LIVSMES opprettes ved innsøking.

FORVEIL kan også opprettes dersom deltaker har barn under 18 år.

1. Filtrer frem deltakers norsk-SPR med NNIR/REPL eller NNIR/REPL42.

2. Generer [*NOVO LAGSM*](../felles/guide_pdf.md){.glightbox}

    Bruk standardverdiene i boksene, inkludert inneværende skoleår.

3. Gå fra SPR via *Other* ⇒ *Module* ⇒ *Selections* for å kontrollere SMS.

4. Kontroller status for fagene.

    Statuskodene er de samme som i SPR, men med X_ foran, f.eks. X_L1 eller X_AP.

    ??? question "Deltaker har allerede fullført faget"

        Sett fagstatus til X_FF.

        Skriv en merknad i norsk-SPR om hvem som har opplyst at deltaker har fullført livsmestring eller foreldreveiledning.

5. Lagre.

## Registrere søkerfag for grunnskole/FVO

1. Filtrer frem aktuell SPR.

    Bruk NGSK-SPR for grunnskole/FVO eller NNIR norsk-SPR for deltakere som tar norskopplæring i FVO.

2. Generer [*GSER DIETT*](../felles/guide_pdf.md){.glightbox}

    ??? quote "Brukerinput for **GSER DIETT**"

        | Boks | Forklaring |
        | --- | --- |
        | 1 | Velg GS-fag eller FVO-fag |
        | 2 | Status som passer for de fleste av de fem fagene |
        | 3 | Inneværende skoleår |

        GS-fag krever at rettighetsstatus registreres for hvert fag.

        FVO-fag brukes bl.a. for deltakere som får opplæring gjennom NAV eller som har fått fullføringsrett i forsøksperioden.

        Skoleåret som registreres i SMS skal ikke endres senere.

3. Gå fra SPR via *Other* ⇒ *Module* ⇒ *Selections*.

4. Kontroller at alle fem fagene er opprettet og endre fagstatus ved behov.

    Se [rutine for endring av modul og status på fag](../fov/endre_sms.md){.glightbox}

    ??? tip "Deltaker ønsker bare opplæring i ett av fagene"

        Det kan være enklere å sette alle fagene til RE_UTS ved generering av GSER DIETT, og deretter endre faget deltaker ønsker til RE.

5. Lagre.

## Slette overflødig ACD { #slette-overflodig-acd }

??? warning "Ta kontakt med SITS-ansvarlig for sletting av ACD"

    Sletting i ACU fjerner data permanent fra SITS.

    Søknaden som skal slettes må ha en annen CAP status enn søknaden som skal beholdes. Ellers kan flere søknader bli slettet.

1. Sett den overflødige søknaden til trukket etter [rutine for registrering av søknad](ny_acd.md){.glightbox}

2. Kontroller *Inntaksår*, *Innsøking*, *CAP status* og *Søker ID* i ACD.

3. Gå til skjermbildet *ACU* og velg fanen *Applications*. [![bilde](../assets/images/gallery.svg){width="15"}](../assets/images/tmp.webp){.glightbox}

4. Fyll inn verdiene for søknaden som skal slettes.

    | Felt | Verdi |
    | --- | --- |
    | Inntaksår | Inntaksår fra ACD |
    | Innsøking | Innsøking fra ACD |
    | CAP Status | ST |
    | Søker ID | Søker ID fra ACD |

5. Velg følgende verdier.

    | Felt | Verdi |
    | --- | --- |
    | Handling når ACD/CAP finnes | Delete CAPs whether or not any exist |
    | Handling for ACD som er ATR'et | Delete CAP if applicant has not been ATR'd |

6. Kontroller at verdiene bare gjelder søknaden som skal slettes.

7. Fjern haken ved *Kjør i prøvemodus?*

8. Klikk *Submit process* ⇒ *Run now*.

9. Kontroller meldingen om at søknaden er slettet.

10. Gå tilbake til ACD og kontroller at de øvrige søknadene til deltaker fortsatt ligger der.