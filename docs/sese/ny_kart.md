# Registrere kartlegging

Kartlegging og testresultater registreres i skjermbildet SAD.

Dataene i SAD brukes bl.a. til å lage vedtak, individuell plan/norskplan og anbefalt opplæring ved overføring av søknad til SPR.

??? warning "Alle data i SAD må være riktige før det fattes vedtak"

    Data fra SAD brukes både i vedtaksbrevet og ved registrering av vedtaket i SPD.

    Feil i SAD kan derfor føre til feil både i vedtaksbrev, SPD og norskplan.

## Registrere NIR-data i SAD

1. Slå opp deltaker i NIR.

2. [Filtrer frem deltaker](../felles/guide.md#filtrere-i-sits) i skjermbildet *SAD* [![bilde](../assets/images/gallery.svg){width="15"}](../assets/images/meny_skjermbilde.webp){.glightbox}

3. Fyll inn datoene fra NIR.

    | Felt | Forklaring |
    | --- | --- |
    | NIR Kategori fra | Datoen deltaker kom inn i aktuell rettighetskategori i NIR |
    | NIR 1.opph.vedt | Første relevante oppholdsvedtak fra NIR |

    *NIR 1.opph.vedt* finnes i NIR under *Grunndata detaljer* ⇒ *Oppholdstillatelser* ⇒ *Vis alle endringer*.

    ??? warning "NIR Kategori fra er allerede utfylt"

        Feltet har tidligere hatt andre navn, bl.a. Ankomstdato og Opph. effektuert.

        Det kan derfor ligge en dato i feltet som ikke stemmer med *Kategori fra* i NIR.

        Det er spesielt viktig å kontrollere datoen for deltakere omfattet av integreringsloven, siden datoen avgjør om fristene skal beregnes fra oppstart av opplæringen.

4. Fyll inn frister og omfang etter hvilket lovverk deltaker er omfattet av.

    === "Introduksjonsloven"

        | Felt | Verdi |
        | --- | --- |
        | NIR 3-årsfrist | Aktuell 3-årsfrist fra NIR for REPL eller RETT. Tom for deltakere med opprinnelig PLIKT. |
        | Introd. 300/600 | 300 eller 600 |
        | Ant. timer SF | 50 |

        3-årsfristen gjelder både norsk og samfunnskunnskap.

    === "Integreringsloven"

        | Felt | Verdi |
        | --- | --- |
        | Integr. Frist fra | Datoen fristene beregnes fra iht. NIR |
        | Integr. Frist NO | Aktuell norskfrist fra NIR |
        | Integr. Frist SF | Aktuell samfunnskunnskapsfrist fra NIR |
        | Ant. timer SF | 50 eller 75 iht. NIR |

        Deltakere som fikk opphold eller ankom landet før 2022 har 50 timer samfunnskunnskap. For de som kom inn fra 2022 er omfanget 75 timer.

        Fyll inn *Integr.36/18/300* etter tabellen under.

        | Verdi | Forklaring |
        | --- | --- |
        | 36 | REPL med 36 måneders norskfrist |
        | 18 | REPL med 18 måneders norskfrist |
        | 36018 | REPL med ukjent utdanningsbakgrunn |
        | 12 | RETT iht. midlertidig kapittel 6A |
        | 300 | PLIKT, 300 timer |
        | 200 | ASYL, 200 timer |

        ??? question "Deltaker har bare plikt"

            *Integr. Frist NO* skal stå tom.

            Det skal registreres frist for samfunnskunnskap, men ikke frist for norskopplæringen.

        ??? warning "Deltaker skal få beregnet fristene fra oppstart"

            For deltakere med *NIR Kategori fra* 01.08.2023 eller senere skal fristene beregnes fra oppstart av opplæringen.

            Hvis deltaker allerede har fått registrert startdato og beregnet frister i NIR, registreres disse i SAD.

            Hvis deltaker ikke har startet i kommunal opplæring ennå, skal *Integr. Frist fra*, *Integr. Frist NO* og *Integr. Frist SF* stå tomme.

            Feltene fylles ut når deltaker får første tilbud om opplæring.

        Se også [rutine for endring av norsk-rettighet](../norsk/endre_norskrett.md){.glightbox} og [rutine for kollektiv beskyttelse](../norsk/ukraina.md){.glightbox}

5. Kontroller om *Obl. prøver - NIR* er riktig.

    Det settes automatisk en hake her for deltakere som har plikt til å ta prøver dersom NIR-dataene er riktig registrert.

6. Lagre.

## Registrere utdanningsbakgrunn

1. Fyll inn *Ant. år skoleg.* med antall år med formell utdanning.

    Feltet kan stå tomt dersom søker ikke har oversikt over hvor mange år vedkommende har vært i utdanning.

2. Fyll inn *Utd. ifølge søker* med høyeste utdanningsnivå som søker oppgir.

3. Skriv nærmere informasjon om utdanningsbakgrunnen i kartleggingsfeltene.

4. For deltakere omfattet av integreringsloven, fyll også inn *Utd. for NO-mål*.

    Her registreres om deltaker har godkjent generell studiekompetanse i Norge, hvilken frist utdanningen gir for deltakere med REPL, og om deltaker har dokumentasjon på utdanningen.

    Dette skal også registreres for deltakere med PLIKT eller RETT.

    Utdanningsbakgrunnen avgjør hvilken frist og hvilket veiledende norskmål deltaker får dersom vedkommende har eller senere får REPL.

5. Sørg for at evt. dokumentasjon på utdanning kommer inn i arkivet.

## Registrere veiledende norskmål

Veiledende norskmål registreres på grunnlag av deltakers utdanningsbakgrunn og norsknivå.

=== "Introduksjonsloven"

    | Kode | Veiledende norskmål |
    | --- | --- |
    | N1 MA2/B1 SA1/A2 | Spor 1, muntlig A2 eller B1, skriftlig A1 eller A2 |
    | N2 MA2/B1 SA2/B1 | Spor 2, muntlig A2 eller B1, skriftlig A2 eller B1 |
    | N3 MB1 SB1 | Spor 3, muntlig B1 og skriftlig B1 |

    Hvis deltaker har nådd B1 innenfor de 550 pliktfestede norsktimene, kan det gis gratis opplæring opp til B2 innenfor rammen av plikttimene.

    Sett i så fall hake ved *Introd. Rett >B1*.

=== "Integreringsloven"

    | Kode | Forklaring |
    | --- | --- |
    | NI MB1 SA2 | Ikke fullført grunnskole, muntlig B1 og skriftlig A2 |
    | NI GS BESTÅTT | Ikke fullført grunnskole, mål om bestått norskfag i grunnskole |
    | NG MB1 SB1 | Fullført grunnskole, muntlig og skriftlig B1 |
    | NG MB2 SB1 | Fullført grunnskole, muntlig B2 og skriftlig B1 |
    | NG MB2 SB2 | Fullført grunnskole, muntlig og skriftlig B2 |
    | NG VG BESTÅTT | Fullført grunnskole, mål om bestått norskfag i VGO |
    | NV MB2 SB1 | Fullført minst videregående med studiekompetanse, muntlig B2 og skriftlig B1 |
    | NV MB2 SB2 | Fullført minst videregående med studiekompetanse, muntlig og skriftlig B2 |
    | NV MC1 SC1 | Fullført minst videregående med studiekompetanse, C1 i alle ferdigheter |
    | NI | Ikke fullført grunnskole, annet norskmål |
    | NG | Fullført grunnskole, annet norskmål |
    | NV | Fullført minst videregående med studiekompetanse, annet norskmål |

    Ved første inntak brukes det veiledende norskmålet iht. utdanningsbakgrunn dersom dette ikke allerede er nådd. Hvis målet er nådd, velges et høyere nivå.

    ??? warning "Velg riktig utdanningsbakgrunn i koden"

        NI, NG og NV skal stemme med deltakers utdanningsbakgrunn.

        | Kode | Utdanningsbakgrunn | Norskfrist for REPL |
        | --- | --- | --- |
        | NI | Ikke fullført grunnskole | 36 måneder |
        | NG | Fullført grunnskole, men ikke studiekompetanse | 36 måneder |
        | NV | Fullført minst videregående med studiekompetanse | 18 måneder |

        Norskmålene fastsettes for hver av de fire ferdighetene når det fattes vedtak.

        Rett og plikt til opplæring opphører når norskmålene er nådd.

??? question "Deltaker har ikke NIR-rettighet"

    Det er ikke nødvendig å registrere et veiledende norskmål for deltakere som ikke vil komme inn i NIR.

    Individuelle mål kan registreres under *Andre mål*.

    For deltakere som forventes å få NIR-rettighet senere, bør veiledende norskmål og øvrige data fylles ut slik at vedtak og plan kan lages uten ny kartlegging.

## Registrere kartlegging og testresultater

1. Registrer utdannings- og yrkesmål.

    Disse brukes i individuell plan eller norskplan.

2. Registrer arbeidserfaring og språkkunnskaper.

    Registrer kunnskaper i fremmedspråk og om disse er tilegnet gjennom språkopplæring.

3. For deltakere med lite skolebakgrunn, registrer resultat fra lesetest på morsmålet eller skolespråket fra oppvekstlandet.

4. Registrer testresultater for norsk og vurdering av digitale ferdigheter.

    Fyll inn *Norsk testtype* og relevante testresultater iht. dokumentasjon for testing og koding av resultater.

5. Fyll inn *Spor/Progresjon* og anbefalt opplæringsnivå.

6. Skriv relevante merknader i kartleggingsfeltene, f.eks. om utdanningsbakgrunn, beståtte norskprøver og gjennomført testing.

    Avslutt merknadene med initialer og dato slik at det er mulig å se hva som er kartlagt når og av hvem.

7. Oppdater dato for *Nivå NO/GS vurdert*.

    *Nivå vurdert av* fylles ut automatisk.

8. Lagre.

## Kartlegge søkere til grunnskole/FVO

Kartlegg utdanningsbakgrunn som for norskopplæring, eller oppdater tidligere kartlegging med nye opplysninger.

1. Registrer resultat fra norsktest dersom det ikke allerede finnes et nyere testresultat.

    ??? question "Deltaker går allerede i norskopplæring"

        Deltaker trenger ikke å testes i norsk.

        Norsklærer oppdaterer nivået når deltaker slutter i norskopplæring.

2. Registrer resultat fra øvrige fagtester.

3. Oppdater *Nivå NO/GS vurdert* med riktig dato.

4. Lagre.

??? question "Søker skal fullføre 10. klasse i ungdomsklassen på Skullerud"

    Disse deltakerne meldes inn av Skullerud og kartlegges ikke på Servicesenteret.

    SAD og anbefalt opplæring forblir tomme.

## Registrere SAD for personer som kun ønsker samfunnskunnskap

Fyll inn NIR-data og frister iht. deltakers rettighet.

??? warning "Ikke registrer kartlegging for personer som kun søker samfunnskunnskap"

    Utdanningsbakgrunn og norskmål kartlegges ikke for disse deltakerne.

    Dersom det ligger kartlegging i SAD fra før, skal denne beholdes selv om den ikke stemmer overens med opplysninger i NIR.

    Hvis personen senere søker norskopplæring, skal det gjøres en ny kartlegging og evt. feil i SAD og NIR rettes opp.

=== "Introduksjonsloven"

    Fyll inn NIR-data som beskrevet under [registrering av NIR-data](#registrere-nir-data-i-sad).

    REPL har 3-årsfrist og PLIKT uten tidligere rett har ikke 3-årsfrist.

    Sett *Ant. timer SF* til 50.

=== "Integreringsloven"

    1. Fyll inn *NIR Kategori fra* og *NIR 1.opph.vedt*.

    2. Fyll inn *Ant. timer SF* med 50 eller 75 iht. NIR.

    3. Fyll inn *Integr.36/18/300*.

        | Rettighet | Verdi |
        | --- | --- |
        | REPL, ikke kartlagt | 36018 |
        | REPL, kartlagt | 36 eller 18 |
        | PLIKT | 300 |

        Hvis det allerede ligger 36 eller 18 i feltet på bakgrunn av kartlegging i Oslo, behold denne verdien.

    4. Fyll inn fristdatoene iht. NIR.

        * Integr. Frist fra
        * Integr. Frist SF
        * Integr. Frist NO dersom denne er beregnet i NIR

        For PLIKT og for REPL hvor norskfristen ikke er beregnet, skal *Integr. Frist NO* stå tom.

    5. For personer som skal få beregnet fristene fra oppstart og ikke har fått startdato i NIR, la alle de tre fristfeltene stå tomme.

    6. Skriv SAMFO i feltet *Nivå vurdert av* dersom SAMFO-avdelingen skal viderebehandle søknaden og fatte vedtak når startdatoen er kjent.

    7. Lagre.

    ??? warning "Oppstart i samfunnskunnskap kan sette i gang norskfristen"

        Informer søker etter [rutine for registrering av søknad](ny_acd.md#personer-som-kun-onsker-samfunnskunnskap){.glightbox}

??? question "Personen har PLIKT i en annen kommune eller har aldri hatt NIR-rettighet i Oslo"

    La alle felt som har med NIR å gjøre stå tomme.

    Personen kan få opplæring mot betaling etter [rutine for registrering av søknad](ny_acd.md){.glightbox}

Når registreringen er ferdig kan det lages [søknadsbekreftelse](ny_acd.md#lage-soknadsbekreftelse){.glightbox} og evt. [vedtak](vedtak.md){.glightbox}