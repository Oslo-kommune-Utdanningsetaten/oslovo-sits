# Fatte vedtak

Vedtak om opplæring registreres i SPD ved generering av vedtaksbrev.

For deltakere med NIR-rettighet registreres vedtaket først i NIR.

??? warning "Kontroller data før du fatter vedtak"

    Opplysninger i STU og SAD brukes ved generering av vedtaksbrev og ved registrering av vedtak i SPD.

    Kontroller derfor at alle relevante data er riktig utfylt.

    Se [rutine for registrering av søknad](ny_acd.md){.glightbox} og [rutine for registrering av kartlegging](ny_kart.md){.glightbox}

## Fatte vedtak om norsk og samfunnskunnskap

1. Registrer vedtak om rett og plikt, eller plikt, i NIR.

    Registrer også spor og språk.

    For deltakere omfattet av integreringsloven registreres norskmålene for de fire ferdighetene.

    For deltakere med REPL iht. integreringsloven må utdanningsbakgrunn registreres slik at NIR kan beregne norskfristen.

2. Kontroller fristene i NIR og legg aktuelle frister inn i SAD.

    Se [rutine for registrering av NIR-data i SAD](ny_kart.md){.glightbox}

    ??? warning "Deltaker skal få beregnet fristene fra oppstart"

        Hvis deltaker ikke har fått registrert startdato i NIR ennå, kan vedtak med endelige frister først fattes når startdatoen er kjent.

        Se også [oversikt over deltakere som trenger vedtak](lister.md){.glightbox}

3. [Filtrer frem deltaker](../felles/guide.md#filtrere-i-sits) i skjermbildet *STU*.

4. Generer [*NOVO FORSKN*](../felles/guide_pdf.md){.glightbox}

    Dette brevet fungerer som søknad om norsk og samfunnskunnskap i WebSak.

    Brevet må genereres før vedtaksbrevet.

5. Generer vedtaksbrev avhengig av hvilket lovverk deltaker er omfattet av.

    === "Introduksjonsloven"

        Generer [*NOVO FORVED*](../felles/guide_pdf.md){.glightbox}

        ??? quote "Brukerinput for **NOVO FORVED**"

            | Boks | Verdi | Forklaring |
            | --- | --- | --- |
            | 1 | RP | Rett og plikt |
            | | P | Plikt |
            | | R | Rett |
            | 2 | J | Registrere vedtaket i SPD |
            | 3 | A | Søknadsdato fra ACD |
            | | D | Dagens dato |
            | | ddmmåå | Annen søknadsdato |
            | | S | Søknadsdato fra eksisterende vedtak i SPD |
            | 4 | J/N | Om deltaker er en ungdom med PLIKT som skal få gratis opplæring i ungdomstilbudet |

        Boks 1 avgjør hvilken vedtakstype som registreres i SPD UDF1.

        | Rettighet | Vedtak Type |
        | --- | --- |
        | REPL | RP_NORSAM |
        | PLIKT | PLIKT_NORSAM |
        | RETT | RETT_NORSAM |

        Så lenge deltaker ikke har gjennomført alle plikttimene i norsk og samfunnskunnskap skal det fattes et førstevedtak om 300 eller 600 timer, selv om timene i ett av fagene er gjennomført.

        ??? question "Deltaker har gjennomført alle plikttimene"

            Se [vedtak om behovsprøvd norskopplæring](#vedtak-om-behovsprovd-norskopplaering).

    === "Integreringsloven"

        Generer [*NOVO VEDTAK*](../felles/guide_pdf.md){.glightbox}

        ??? quote "Brukerinput for **NOVO VEDTAK**"

            | Boks | Verdi | Forklaring |
            | --- | --- | --- |
            | 1 | J | Registrere vedtaket i SPD |
            | 2 | J/N | Om deltaker er en ungdom med PLIKT som skal få gratis opplæring i ungdomstilbudet |
            | 3 | A | Søknadsdato fra ACD |
            | | D | Dagens dato |
            | | ddmmåå | Annen søknadsdato |
            | | S | Søknadsdato fra eksisterende vedtak i SPD |
            | 4-7 | Norskmål | Norskmål for muntlig, skriving, lesing og lytting |

            Hvis målet er å bestå norskfaget i grunnskole eller videregående, bruk hhv. GS eller VG for MUNTLIG og SKRIVE. La LESE og LYTTE stå tomme.

        Vedtakstypen i SPD bestemmes av deltakers rettighet i STU.

        | Rettighet | Vedtak Type |
        | --- | --- |
        | REPL | RPNORSK |
        | PLIKT | PNORSK |

        For REPL må utdanningsbakgrunn og norskfrist på 18 eller 36 måneder stemme overens.

        For PLIKT registreres omfang på 300 timer, uavhengig av utdanningsbakgrunn.

        Antall timer samfunnskunnskap er 50 eller 75 iht. opplysningene i SAD.

        ??? question "Deltaker har RETT iht. midlertidig kapittel 6A"

            Se [rutine for kollektiv beskyttelse](../norsk/ukraina.md){.glightbox}

6. [Kontroller vedtaket](#kontrollere-vedtak).

7. Lag [individuell plan eller norskplan](#lage-individuell-plan-eller-norskplan).

## Vedtak fra andre kommuner { #vedtak-fra-andre-kommuner }

Vedtak og timer fra andre kommuner må ved behov registreres i SITS for at timeregnskapet skal bli riktig.

Dette er spesielt viktig for deltakere omfattet av introduksjonsloven.

??? question "Deltaker har ikke fullført plikttimene i tidligere hjemkommune"

    Fatt førstevedtak i SITS på vanlig måte.

    Registrer deltatte timer fra tidligere hjemkommune etter [rutine for overføring av søknad](overfør.md#registrere-nir-timer-fra-andre-kommuner){.glightbox}

??? question "Deltaker har fullført alle plikttimene i tidligere hjemkommune"

    Førstevedtaket fra tidligere hjemkommune må registreres i SPD dersom deltaker skal få behovsprøvd norskopplæring i Oslo.

    1. Generer NOVO FORVED fra STU slik at førstevedtaket registreres i SPD.
    2. Gå til SPD og kontroller at vedtaket er riktig registrert.
    3. Sett *Vedtaksdato* til datoen for førstevedtaket i NIR.
    4. Skriv hvilken kommune som fattet vedtaket i merknadsfeltet eller feltet *Beskrivelse*.
    5. Lagre.
    6. Gå tilbake til STU via *Goto* ⇒ *Related Documents*.
    7. Marker NOVO FORVED som ble generert og klikk *Delete*.

    Brevet skal ikke sendes til deltaker siden det bare ble laget for å registrere et tidligere vedtak i SPD.

    Hvis deltaker allerede har gjennomført samfunnskunnskap eller fått fritak, skal det ikke opprettes samfo-SPR for videre opplæring.

??? question "Deltaker har behovsprøvde vedtak fra tidligere hjemkommuner"

    Hvis deltaker har flere behovsprøvde vedtak fra andre kommuner, registreres disse samlet som ett behovsprøvd vedtak i SPD.

    1. Filtrer frem deltaker i SPD.
    2. Registrer et behovsprøvd vedtak med vedtaksdato fra første behovsprøvde vedtak i NIR.
    3. Legg summen av de gjennomførte behovsprøvde timene inn i vedtaket.
    4. Skriv hvilken kommune, evt. hvilke kommuner, som har fattet vedtakene i merknadsfeltet eller feltet *Beskrivelse*.
    5. Lagre.

Deltatte timer fra andre kommuner registreres i SPRS etter at søknaden er overført.

Se [rutine for registrering av NIR-timer fra andre kommuner](overfør.md#registrere-nir-timer-fra-andre-kommuner){.glightbox}

## Vedtak om behovsprøvd norskopplæring { #vedtak-om-behovsprovd-norskopplaering }

Gjelder deltakere omfattet av introduksjonsloven som har rett til behovsprøvd norskopplæring.

1. [Filtrer frem deltaker](../felles/guide.md#filtrere-i-sits) i skjermbildet *STU*.

2. Generer [*NOVO BEHSKN*](../felles/guide_pdf.md){.glightbox}

    ??? quote "Brukerinput for **NOVO BEHSKN**"

        | Boks | Verdi | Forklaring |
        | --- | --- | --- |
        | 1 | 500 | Antall timer det søkes om |
        | 2 | DD | Bruk dagens dato som søknadsdato |

        500 timer er standard, men vurder å innvilge færre timer hvis deltaker nærmer seg 5-årsfristen eller sluttmålet for norskopplæringen.

        Verdien SPD i boks 2 brukes av skolene når søknad med søknadsdato allerede er registrert i SPD.

    NOVO BEHSKN oppretter en søknad om behovsprøvde norsktimer i SPD og lager en søknadsbekreftelse som sendes til deltaker.

3. Generer [*NOVO BEHVED*](../felles/guide_pdf.md){.glightbox}

    ??? quote "Brukerinput for **NOVO BEHVED**"

        | Boks | Verdi | Forklaring |
        | --- | --- | --- |
        | 1 | J | Registrere vedtaket i SPD |
        | 2 | Blank | Søknadsdato hentes fra søknaden som allerede ligger i SPD |

    Brevet endrer søknaden i SPD til et innvilget vedtak og lager et vedtaksbrev som sendes til deltaker.

4. [Kontroller vedtaket](#kontrollere-vedtak).

## Vedtak om kun samfunnskunnskap { #vedtak-om-kun-samfunnskunnskap }

For personer som kun ønsker samfunnskunnskap må det kontrolleres om det fortsatt er mulig å fatte vedtak i NIR.

Se [rutine for registrering av søknad](ny_acd.md){.glightbox} og [rutine for registrering av SAD](ny_kart.md){.glightbox}

??? warning "Deltaker skal ikke ha vedtak"

    Det skal ikke fattes vedtak om samfunnskunnskap for:

    * Deltakere bosatt i andre kommuner.
    * Deltakere som er registrert med NBET/BETAL.
    * Deltakere med kollektiv beskyttelse som får tilbud om samfunnskunnskap.

    Hvis rettigheten er beregnet til BETAL i NSER SAMSKN, skal det ikke fattes vedtak i NIR eller SITS.

    Deltakere med kollektiv beskyttelse får bare vedtak om rett til språkopplæring, NOVO R34VED.

=== "Introduksjonsloven"

    1. Registrer vedtaket i NIR.

    2. Hvis det fortsatt er mulig å fatte vedtak i NIR, generer [*NOVO FORVED*](../felles/guide_pdf.md){.glightbox} fra STU.

        Vedtaket skal omhandle både norsk og samfunnskunnskap selv om deltaker bare ønsker samfunnskunnskap.

        Det er da ikke nødvendig å fatte nytt vedtak dersom deltaker senere ønsker norskopplæring.

    3. Kontroller at vedtaket er riktig registrert i SPD.

        Vedtaket må være registrert i SPD for at 50 planlagte timer samfunnskunnskap skal komme inn i samfo-SPRS.

        Hvis deltaker senere ønsker norskopplæring, brukes vedtaket også til å beregne planlagte norsktimer på norsk-SPRS.

    4. Lag individuell plan med begrunnelse for hvorfor deltaker ikke skal ha norskopplæring.

=== "Integreringsloven"

    1. Kontroller om deltaker har fått beregnet frist for samfunnskunnskap i NIR.

        Hvis fristen er kjent, kan vedtaket fattes ved søknadstidspunktet.

        Hvis deltaker skal få beregnet fristen fra oppstart av opplæringen og startdatoen ikke er kjent, må SAMFO-avdelingen fatte vedtak når deltaker har startet.

        Se [kvalitetssikring av startdato](#kvalitetssikre-startdato-for-samfunnskunnskap).

    2. Registrer vedtaket i NIR.

        For personer som ikke er kartlagt for norskopplæring i Oslo skal det ikke registreres norskmål.

        For REPL skal det heller ikke registreres utdanningsbakgrunn som grunnlag for beregning av norskfristen.

        Ikke registrer norskmål og utdanningsbakgrunn fra tidligere kommuner på nytt uten at opplysningene er verifisert gjennom kartlegging i Oslo.

        ??? question "Hvilken startdato skal registreres i NIR?"

            | Situasjon | Startdato |
            | --- | --- |
            | Det finnes startdato i NIR | Fristgrunnlaget fra NIR |
            | Kategori fra før 01.08.2023, ingen startdato i NIR | Søknadsdato |
            | Kategori fra 01.08.2023, ingen startdato i NIR | Kvalitetssikret startdato fra SAD |

        ??? warning "Det er ikke lenger mulig å fatte vedtak i NIR"

            Da skal det heller ikke fattes vedtak i SITS.

            Dette kan skje dersom samfunnskunnskapsfristen er utgått og norskopplæringen er avsluttet pga. nådd norskmål, fritak, gjennomført timeomfang eller utgått frist.

            Kontroller om deltaker skal ha NBET/BETAL i stedet for NNIR-SPR. Dette bør helst kontrolleres før det gis tilbud om opplæring.

    3. Generer [*NSER SAMVED*](../felles/guide_pdf.md){.glightbox} fra STU.

        ??? quote "Brukerinput for **NSER SAMVED**"

            | Boks | Verdi | Forklaring |
            | --- | --- | --- |
            | 1 | J | Registrere vedtaket i SPD |
            | 2 | A | Søknadsdato fra ACD |
            | | D | Dagens dato |
            | | ddmmåå | Annen søknadsdato |
            | | S | Søknadsdato fra vedtak i SPD |
            | 3 | J/N | Om norskopplæringen er avsluttet iht. NIR |

        NSER SAMVED omhandler bare samfunnskunnskap.

        Brevet beregner rettighet og gir informasjon om plikttimer, prøver, frist og fritak.

        For REPL tas det også hensyn til Oslo VOs praksis med gratis opplæring i inntil 3 år, selv om fristen for gjennomføring av samfunnskunnskap er ett år.

        ??? warning "Jeg må generere NSER SAMVED på nytt"

            Velg N i boks 1 dersom vedtaket allerede ligger i SPD.

            Rett evt. feil i SPD manuelt.

            Hvis det ikke ble opprettet et vedtak i SPD ved første generering, velg J på nytt.

    4. Kontroller at vedtaket er riktig registrert i SPD.

        | Rettighet | Vedtak Type |
        | --- | --- |
        | REPL | RPSAMF |
        | PLIKT | PSAMF |

        Det skal ikke ligge norskmål i disse vedtakene.

        Vedtaket må være registrert i SPD for at 50 eller 75 planlagte timer skal komme inn i samfo-SPRS.

    5. Lag norskplan med begrunnelse for hvorfor deltaker ikke skal ha norskopplæring.

### Kvalitetssikre startdato for samfunnskunnskap { #kvalitetssikre-startdato-for-samfunnskunnskap }

Gjelder deltakere som skal få beregnet fristene fra oppstart i opplæringen.

SAMFO-avdelingen fatter vedtak for deltakere som har SAMFO i feltet *Nivå vurdert av* i SAD.

1. Gå til skjermbildet *SCL* og skriv SER i *Kode og navn*.

2. Generer [*NSER FRIST*](../felles/guide_pdf.md){.glightbox}

    Rapporten bør tas ut ca. en uke etter hver kursstart i samfunnskunnskap, og når nye deltakere tas inn underveis i kurset.

3. Kontroller at startdato i rapporten stemmer med *Integr. Frist fra* i SAD.

4. Kontroller at deltaker faktisk har startet i opplæringen.

    Det forutsetter at lærer har ført fravær og at deltakere som ikke har møtt, er fjernet fra kurset.

    Hvis deltatte samfunnskunnskapstimer i rapporten er større enn 0, kan det fattes vedtak.

    === "Deltaker møtte første kursdag"

        Bruk startdatoen fra NSER FRIST og kontroller at fristen NIR beregner, stemmer med *Integr. Frist SF* i SAD.

    === "Deltaker møtte senere enn første kursdag"

        Vurder om deltaker hadde en gyldig grunn til å ikke møte første kursdag.

        Hvis deltaker ikke hadde en gyldig grunn, kan opprinnelig startdato beholdes.

        Hvis deltaker hadde en gyldig grunn, kan fristen korrigeres på en av følgende måter:

        **Innvilge permisjon**

        Hvis fraværet kvalifiserer til godkjent permisjon, fatt vedtak om permisjon i NIR og SITS for perioden deltaker ikke kunne møte.

        Se [rutine for permisjon fra opplæring](../norsk/permisjon_norsk.md){.glightbox}

        Opprinnelig startdato beholdes, men fristene utvides.

        **Endre startdato**

        Gjør følgende i denne rekkefølgen:

        1. Fjern deltaker fra kursdagene før faktisk oppstart.
        2. Blank ut fristdatoene i SAD som ble lagt inn ved opprinnelig kursstart.
        3. Send et nytt innkallingsbrev med riktig startdato.

        Se [rutine for å melde deltaker av og på kurs](../felles/bytte_klasse.md){.glightbox}

    === "Deltaker møtte ikke"

        1. Skriv en merknad i SPR om hvilket tilbud deltaker fikk, at det ikke ble tatt imot og evt. hvorfor.
        2. Fjern deltaker fra hele kurset.
        3. Blank ut fristdatoene i SAD som ble lagt inn ved det aktuelle tilbudet.

        Ikke slett tilbudsbrevet. Det dokumenterer at kommunen har gitt deltaker et tilbud.

        For deltakere som uten gyldig grunn har takket nei til eller ikke møtt til flere tilbud, kan det vurderes å fatte vedtak med startdato fra siste tilbud, dersom det fortsatt er mulig å fatte vedtak i NIR.

    ??? warning "Ikke endre bare fristdatoene i SAD"

        Hvis deltaker fortsatt er registrert på det opprinnelige kurset, vil de gamle datoene automatisk legges inn igjen.

        Fjern derfor først kursdagene som ikke skal være med i beregningen, og blank deretter ut fristdatoene i SAD.

        SITS beregner nye frister fra første relevante tilbud om norsk eller samfunnskunnskap.

        Livsmestring og foreldreveiledning utløser ikke fristdatoer i SAD.

5. Når startdatoen er kvalitetssikret, registrer vedtaket i NIR og kontroller fristene.

6. Generer NSER SAMVED som beskrevet over.

??? warning "Ikke fatt vedtak for tidlig eller for sent"

    Hvis vedtaket fattes før det er avklart når deltaker startet, kan startdato og frister bli feil.

    Hvis vedtaket fattes for sent, vil deltatte timer og fravær ikke kunne registreres i NIR før vedtaket foreligger. Manglende vedtak påvirker også kommunens tilskudd for REPL-deltakere.

## Kontrollere vedtak { #kontrollere-vedtak }

1. Gå fra STU via *Other* ⇒ *Personal Details* til SPD.

2. Klikk på *UDF*-knappen og kontroller at vedtaket er riktig registrert. [![bilde](../assets/images/gallery.svg){width="15"}](../assets/images/meny_udf.webp){.glightbox}

    Kontroller bl.a.:

    * Vedtakstype og vedtaksstatus
    * Vedtaksdato og søknadsdato
    * Utdanningsbakgrunn
    * Omfang og antall timer samfunnskunnskap
    * Startdato og sluttdato
    * Norskmål for de fire ferdighetene

    Hvilke felt som skal være utfylt avhenger av type vedtak.

3. Gå tilbake til STU eller ACD avhengig av hvor brevet ble generert.

4. Gå via *Goto* ⇒ *Related Documents* og åpne vedtaksbrevet med *View*.

5. Les gjennom brevet og kontroller at innholdet stemmer.

    ??? warning "Det er røde feilmeldinger eller manglende tekst i vedtaksbrevet"

        Kontroller om data i STU og SAD er riktige, og om alle boksene ble fylt ut riktig ved generering av brevet.

        Rett evt. feil og generer brevet på nytt.

    ??? warning "Det ligger feil data i SPD"

        Feil i SPD må rettes manuelt.

        Det er ikke tilstrekkelig å generere et nytt vedtaksbrev, siden eksisterende data i SPD ikke nødvendigvis overskrives.

        Dette gjelder også *Sluttdato* og norskmål.

        Norskmålene i norskplanen hentes fra SPD.

6. Rett evt. feil og lag nytt brev samme dag.

    ??? warning "Brevet har allerede blitt arkivert i WebSak"

        Brev som inneholder feil kan slettes i SITS dersom de ikke allerede er sendt til WebSak.

        Ikke slett brev som allerede er arkivert i WebSak.

        Arkiveringsdato kan kontrolleres i UDF for brevet i *Related Documents*.

    Se også [rutine for generering og kontroll av brev](../felles/guide_pdf.md){.glightbox}

7. Generer evt. [*FOVO VEDOVR*](../felles/guide_pdf.md){.glightbox} fra STU for å kontrollere vedtakshistorikken.

## Lage individuell plan eller norskplan { #lage-individuell-plan-eller-norskplan }

Den første individuelle planen for deltakere omfattet av introduksjonsloven, eller norskplanen for deltakere omfattet av integreringsloven, lages samtidig med vedtaket om opplæring.

Begge planene omhandler norsk og samfunnskunnskap.

1. Kontroller at vedtaket om opplæring er registrert i SPD.

    Planen henter vedtaksdato og norskmål fra SPD.

2. Filtrer frem deltaker i STU.

3. Generer [*NOVO IPNOR1*](../felles/guide_pdf.md){.glightbox}

    ??? quote "Brukerinput for **NOVO IPNOR1**"

        | Boks | Forklaring |
        | --- | --- |
        | 1 | Hvilke fag deltaker skal ha opplæring i |
        | 2 | Begrunnelse dersom deltaker ikke skal ha samfunnskunnskap |
        | 3 | Begrunnelse dersom deltaker ikke skal ha norskopplæring |
        | 4 | Undervisningsspråk for samfunnskunnskap |
        | 5 | Ønsket opplæringssted for norsk |

        Standardbegrunnelse kan velges ved hjelp av kode. Det kan også skrives en individuell begrunnelse.

        Undervisningsspråk og opplæringssted kan hentes fra siste aktuelle søknad i ACD ved å bruke A, eller fylles inn manuelt.

    ??? question "Deltaker skal bare ha samfunnskunnskap"

        Sett boks 1 til SF.

        La boks 2 stå tom.

        Velg eller skriv en begrunnelse i boks 3.

        Fyll inn undervisningsspråk i boks 4.

        Boks 5 er ikke relevant og kan beholdes med standardverdien A.

    ??? question "Deltaker er i introduksjonsprogram"

        Deltakere omfattet av integreringsloven som er i introduksjonsprogram skal få en felles integreringsplan fra bydelen.

        Denne skal inneholde sluttmål og tiltak for introduksjonsprogrammet og norskplanen fra Oslo VO.

        Når introduksjonsprogrammet er avsluttet og deltaker fortsetter i norsk og/eller samfunnskunnskap, skal Oslo VO lage og sende en egen norskplan.

4. Kontroller at planen er riktig.

For senere endringer i norskplan, se [rutine for endring av norskplan](../norsk/endre_norskplan.md){.glightbox}

## Deltaker som tidligere bare ønsket samfunnskunnskap søker norskopplæring

Deltaker må søke om norskopplæring og kartlegges på vanlig måte.

Se [registrering av søknad](ny_acd.md){.glightbox} og [registrering av kartlegging](ny_kart.md){.glightbox}

=== "Introduksjonsloven"

    Hvis deltaker fortsatt har rett og/eller plikt til norskopplæring, trenger det ikke å fattes nytt vedtak i NIR eller SPD.

    1. Generer NOVO FORSKN fra STU.
    2. Generer et nytt vedtaksbrev NOVO FORVED.
    3. Generer en ny NOVO IPNOR1 som også omhandler norskopplæringen.

    ??? question "Deltaker har ikke lenger rett eller plikt til norskopplæring"

        Hvis norskopplæringen er avsluttet, f.eks. pga. nådd B1 eller utgått 5-årsfrist, generer NOVO NORBET fra STU.

        Deltaker må betale for norskopplæringen.

        Det skal ikke fattes nytt vedtak eller lages individuell plan.

=== "Integreringsloven"

    1. Registrer utdanningsbakgrunn og norskmål i NIR slik at tidligere vedtak blir fullstendig.

    2. Kontroller om deltaker fortsatt har rett og/eller plikt til norskopplæring.

        ??? question "Norskopplæringen er avsluttet i NIR"

            Generer NOVO NORBET fra STU.

            Deltaker må betale for norskopplæringen.

            Det skal ikke fattes vedtak eller lages norskplan.

    3. Hvis deltaker fortsatt har rett og/eller plikt, generer NOVO FORSKN fra STU.

    4. Gå til SPD og avbryt vedtaket som bare omhandler samfunnskunnskap.

        | Vedtak Type | Ny Vedtak Status |
        | --- | --- |
        | RPSAMF | AVBRUTT_RP/PR |
        | PSAMF | AVBRUTT_RP/PR |

        Klikk *Apply* og lagre.

    5. Generer NOVO VEDTAK fra STU.

        Kontroller at det nye vedtaket ligger i SPD med status INNVLG.

        | Rettighet | Vedtak Type |
        | --- | --- |
        | REPL | RPNORSK |
        | PLIKT | PNORSK |

    6. Generer ny NOVO IPNOR1 som også omhandler norskopplæringen.

## Fatte vedtak om grunnskole

1. [Filtrer frem NGSK-søknaden](../felles/guide.md#filtrere-i-sits) i skjermbildet *ACD*.

2. Generer [*GSER VEDTAK*](../felles/guide_pdf.md){.glightbox}

    ??? quote "Brukerinput for **GSER VEDTAK**"

        | Boks | Verdi | Forklaring |
        | --- | --- | --- |
        | 1 | J | Registrere vedtaket i SPD |
        | 2 | Fag | Fjern fag deltaker ikke har rett til |
        | 3 | V | Standardbegrunnelse for voksne |
        | | U | Standardbegrunnelse for ungdom som skal fullføre 10. klasse på Skullerud |
        | | Fritekst | Individuell begrunnelse |
        | 4 | Fritekst | Evt. tilleggsbegrunnelse |
        | 5 | V/A | Standardinformasjon for voksne |
        | | U | Standardinformasjon for ungdom som skal fullføre 10. klasse på Skullerud |
        | | Fritekst | Individuell informasjon |
        | 6 | Fritekst | Evt. tilleggsinformasjon |

3. Kontroller at vedtaket er riktig registrert i SPD.

4. Kontroller vedtaksbrevet.

5. Gå videre til [overføring av søknad](overfør.md){.glightbox}

??? question "Deltaker har et grunnskolevedtak fra før"

    Ved generering av nytt grunnskolevedtak vil det tidligere vedtaket automatisk settes til avbrutt.

    Dette gjelder også når deltaker får innvilget rett etter et tidligere avslag, eller får avslag på en ny søknad etter å ha gjennomført opplæringen.

    Kontroller i SPD at det nyeste vedtaket er det gjeldende.

??? warning "Deltaker skal ha FVO som tiltak i regi av NAV"

    Det skal ikke fattes vedtak om rett til grunnskole på grunnlag av at deltaker får opplæringen som tiltak i regi av NAV.

## Avslag på søknad om grunnskole

1. Filtrer frem NGSK-søknaden i ACD.

2. Generer [*GSER AVSVED*](../felles/guide_pdf.md){.glightbox}

    Skriv en individuell begrunnelse for avslaget.

    Det kan også gis informasjon om hva søker kan gjøre i stedet for å ta grunnskoleopplæring.

3. Kontroller at vedtaket og vedtaksbrevet er riktige.

4. Avslutt søknaden i ACD.

    | Felt | Verdi |
    | --- | --- |
    | Kval status | IK |
    | Avgjørelse | A |

5. Skriv evt. intern informasjon om saksbehandlingen og avgjørelsen i feltet *ACD*.

6. Lagre.

## Vedtak om utsatt start

Se [rutine for behandling av søknad om utsatt start](utsatt_start.md){.glightbox}