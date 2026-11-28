# Spinnvill
[![Bygg og deploy Spinnvill](https://github.com/navikt/helse-spinnvill/actions/workflows/main.yml/badge.svg)](https://github.com/navikt/helse-spinnvill/actions/workflows/main.yml)

Vurderer avviket mellom inntekten sykepengene beregnes ut fra, og inntekten som er rapportert til a-ordningen (folketrygdloven § 8-30 andre ledd).

## Hva appen gjør

- Når Spesialist ber om en avviksvurdering, sammenligner Spinnvill beregningsgrunnlaget med sammenligningsgrunnlaget og regner ut avviket.
- Sammenligningsgrunnlaget er inntektene som er rapportert til a-ordningen. Spinnvill henter dem første gang en person og et skjæringstidspunkt skal vurderes, og lagrer vurderingen.
- Hvis det finnes en vurdering fra før og beregningsgrunnlaget ikke har endret seg, gjenbruker Spinnvill den. Ellers lager den en ny vurdering.
- Spinnvill lager subsumsjoner for § 8-30 første og andre ledd.

## Integrasjoner

- **Mottar** behovet `Avviksvurdering` fra Spesialist på rapiden.
- **Henter** inntekter fra a-ordningen ved å sende behovet `InntekterForSammenligningsgrunnlag` på rapiden. Sparkel-inntekt svarer på det.
- **Svarer** Spesialist med avviksvurderingen på rapiden.
- **Sender** subsumsjonene på rapiden.

## Moduler

| Modul | Hva den gjør |
|---|---|
| `spinnvill-app` | Selve appen. Lytter på rapiden og publiserer svarene. |
| `spinnvill-avviksvurdering` | Domenelogikken for avviksvurderingen. |
| `spinnvill-db` | Databasen der vurderingene og behovene lagres. |
| `spinnvill-felles` | Felles domenetyper. |
| `spinnvill-opprydding-dev` | Egen app som sletter personer fra databasen i dev. |

## Avviksvurdering
### Beslutningstre for avviksvurdering
```mermaid
flowchart TD
    start((Nytt 
    avviksvurdering-
    behov))
    finnes_ubesvart_behov{Finnes et 
    ubesvart behov 
    for fnr og 
    skjæringstidspunkt?}
    ubesvart_behov_finnes(Ignorer nytt behov)
    finnes_tidligere_avviksvurdering{Lagre behov
    Er det 
    avviksvurdert 
    tidligere?
    }
    hent_sammenligningsgrunnlag(Hent sammenligningsgrunnlag)
    finn_riktig_avviksvurdering(Finn avviksvurdering med riktig ID)
    forskjellige_beregningsgrunnlag{
    Er
beregningsgrunnlagene
forskjellige?
}
    gjør_avviksvurdering(Gjør avviksvurdering)
    ikke_gjør_avviksvurdering(Ikke gjør en ny avviksvurdering)
    
    start --> finnes_ubesvart_behov
    finnes_ubesvart_behov -- ja --> ubesvart_behov_finnes
    finnes_ubesvart_behov -- nei --> finnes_tidligere_avviksvurdering
    finnes_tidligere_avviksvurdering -- nei --> hent_sammenligningsgrunnlag
    finnes_tidligere_avviksvurdering -- ja --> forskjellige_beregningsgrunnlag
    forskjellige_beregningsgrunnlag -- nei --> ikke_gjør_avviksvurdering
    forskjellige_beregningsgrunnlag -- ja --> gjør_avviksvurdering
    hent_sammenligningsgrunnlag -. Løsning på behov .-> finn_riktig_avviksvurdering --> gjør_avviksvurdering
```

### Kommunikasjonsflyt for avviksvurdering
```mermaid
sequenceDiagram
  participant Spes as Spesialist
  participant Spinn as Spinnvill
  participant Kafka
  participant Db as DB
  
  Spes ->> Spinn: Avviksvurdering-behov
  alt har ubesvart behov
  Spinn ->> Spinn: ignorer nytt behov
  else har ikke ubesvart behov
    Spinn ->> Db: lagre nytt behov
    alt har gjort avviksvurdering før
      alt har forskjellig beregningsgrunnlag
        Spinn ->> Spinn: Vurder avvik
        Spinn ->> Spes: Løs behov: ny avviksvurdering foretatt
      else har ikke forskjellig beregningsgrunnlag
       Spinn ->> Spes: Løs behov: ny avviksvurdering ikke foretatt
      end
    else har ikke gjort avviksvurdering før
      Spinn -->> Kafka: Hent sammenligningsgrunnlag
      Kafka -->> Spinn: Sammenligningsgrunnlag
      Spinn ->> Db: Hent behov for gitt ID
      Db ->> Spinn: Avviksvurdering-behov
      Spinn ->> Spinn: Vurder avvik
      Spinn ->> Spes: Løs behov: ny avviksvurdering foretatt
    end
  end
```

### Datamodell for avviksvurdering
```mermaid
erDiagram
    AVVIKSVURDERING ||--o{ BEREGNINGSGRUNNLAG: har
    AVVIKSVURDERING ||--|{ SAMMENLIGNINGSGRUNNLAG: har
    SAMMENLIGNINGSGRUNNLAG ||--|{ MANEDSINNTEKT: har
  
    AVVIKSVURDERING {
      string foedselsnummer PK
      date skjaeringstidspunkt PK
      timestamp opprettet
    }

    SAMMENLIGNINGSGRUNNLAG {
      string arbeidsgiverreferanse
    }
    
    MANEDSINNTEKT {
        float inntekt
        int year
        int month
        string fordel
        string beskrivelse
        enum inntektstype
    }
  
    BEREGNINGSGRUNNLAG {
      string arbeidsgiverreferanse
      float aarsinntekt
    }
```

## Henvendelser
Spørsmål knyttet til koden eller prosjektet kan stilles som issues her på GitHub.

### For NAV-ansatte
Interne henvendelser kan sendes via Slack i kanalen [#sykepenger-værsågod](https://nav-it.slack.com/archives/C019637N90X).

## Format på Commit-meldinger 
I dette repoet skal det commites på dette formatet:
- `[gitmoji] [teksten din]`

  gitmoji finner du her: (https://gitmoji.dev/)
- Eksempel: ✅ Test automatisering uten varsel

NB: Husk å bytte til å bruke unicode characters i stedet for `:<emote>:` notasjon
