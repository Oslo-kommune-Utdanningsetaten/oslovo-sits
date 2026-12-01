# Registrere nytt individ i SITS

Før det opprettes en ny søknad må du kontrollere om personen er registrert i SITS fra før.

## Finne eksisterende person

1. Gå til skjermbildet *QED* [![bilde](../assets/images/gallery.svg){width="15"}](../assets/images/meny_skjermbilde.webp){.glightbox}

2. Fyll inn fødselsnummer og fødselsdato og trykk *Find*.

3. Hvis personen finnes fra før, klikk på personen for å komme tilbake til QED.

4. Legg til aktuell søknadskategori i *Interesse*.

    | Interesse | Forklaring |
    | --- | --- |
    | INN NO | Inntak norskopplæring |
    | INN SAM | Inntak samfunnskunnskap |
    | INN GS | Inntak grunnskole |

    INN GS brukes også for søkere til forberedende voksenopplæring.

    Hvis personen har søkt samme type opplæring tidligere, trenger du ikke fylle inn noe mer i QED.

5. Gå til STU og kontroller personalia, inkludert navn, adresse, mobilnummer, e-post, statsborgerskap og evt. DUF-nummer.

    Se [rutine for endring av personalia](../felles/personalia.md){.glightbox}

    ??? warning "Personen har fått nytt fødselsnummer"

        Hvis personen er registrert med D-nummer eller fiktivt fødselsnummer og har fått ekte fødselsnummer, må dette meldes inn via USD.

        Ikke endre fødselsnummeret i STU. Dette må gjøres sentralt i alle systemene samtidig.

## Registrere ny person

1. Gå til skjermbildet *QED* og søk etter personen som beskrevet over.

2. Hvis personen ikke finnes, klikk *Create New*.

3. Slå opp personen i Fiks (Folkeregisteret).

4. Fyll inn personalia og kontaktinformasjon i QED [![bilde](../assets/images/gallery.svg){width="15"}](../assets/images/tmp.webp){.glightbox}

    * Fullstendig navn
    * Fødselsnummer og fødselsdato
    * DUF-nummer hvis kjent
    * Statsborgerskap
    * Adresse
    * Mobilnummer
    * E-post
    * Kontaktform
    * Kontaktspråk dersom dette ikke er norsk

    ??? warning "Personen er ikke folkeregistrert i Oslo"

        Folkeregistrert adresse i Oslo er en forutsetning for ordinær gratis opplæring i norsk og samfunnskunnskap eller grunnskole i Oslo.

    ??? warning "Fødselsdato stemmer ikke med fødselsnummer"

        Dette kan være tilfelle for personer som har fått satt fødselsdato til 1. januar.

        I SITS må fødselsdato og fødselsnummer stemme overens.

        Det viktigste er at riktig fødselsnummer registreres. Bruk derfor fødselsdatoen som samsvarer med fødselsnummeret.

        Skriv evt. en merknad i ACD eller SPR om personens faktiske fødselsdato.

5. For søkere til norsk og samfunnskunnskap, slå opp personen i NIR for å kontrollere rettighet i Oslo kommune.

    Søk fortrinnsvis på DUF-nummer, evt. fødselsnummer eller D-nummer.

    For søkere til grunnskole kan det også være nyttig å kontrollere om personen har rett eller plikt til norskopplæring.

6. Fyll inn *Interesse* med INN NO, INN SAM og/eller INN GS avhengig av hvilken opplæring personen søker.

7. Klikk *Generate/Update*.

8. Kontroller at personen har fått et ESD-nummer som starter med ENQ. [![bilde](../assets/images/gallery.svg){width="15"}](../assets/images/tmp.webp){.glightbox}

    ??? warning "Jeg får feilmelding eller har registrert feil personalia"

        Hvis det kommer feilmelding ved generering, eller du oppdager feil i ID-nummer, kjønn eller tittel, bør feilregistreringen slettes før du går videre.

        Generer [*FOVO SLETTE*](../felles/guide_pdf.md){.glightbox} fra QED.

        Registrer deretter personen på nytt slik at personen får et nytt ESD-nummer.

        Hvis feilregistreringen brukes videre i QAS, kan det opprettes en tom STU som ikke er knyttet til ESD.

9. Gå videre til [registrering av søknad](ny_acd.md){.glightbox}

    STU opprettes når søknaden genereres fra QAS hvis personen ikke har STU fra før.