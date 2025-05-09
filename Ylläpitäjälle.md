## Ajopäiväkirja

```sql
-- View: public.ajopaivakirja

-- DROP VIEW public.ajopaivakirja;

CREATE OR REPLACE VIEW public.ajopaivakirja
 AS
 SELECT lainaus.rekisterinumero,
    auto.merkki,
    lainaus.hetu,
    lainaaja.sukunimi,
    lainaaja.etunimi,
    date_trunc('minute'::text, lainaus.lainausaika) AS otto,
    date_trunc('minute'::text, lainaus.palautus) AS palautus
   FROM auto
     JOIN lainaus ON auto.rekisterinumero::text = lainaus.rekisterinumero::text
     JOIN lainaaja ON lainaus.hetu = lainaaja.hetu
  ORDER BY lainaus.lainausaika DESC;

ALTER TABLE public.ajopaivakirja
    OWNER TO postgres;
COMMENT ON VIEW public.ajopaivakirja
    IS 'Ajopäiväkirja kaikista autoista ja ajoista';

GRANT SELECT ON TABLE public.ajopaivakirja TO autolainaus;
GRANT ALL ON TABLE public.ajopaivakirja TO postgres;


```

## Autoittain

```sql
-- View: public.autoittain

-- DROP VIEW public.autoittain;

CREATE OR REPLACE VIEW public.autoittain
 AS
 SELECT auto.rekisterinumero,
    auto.merkki,
    auto.malli,
    lainaaja.hetu,
    lainaaja.sukunimi,
    lainaaja.etunimi,
    date_trunc('minute'::text, lainaus.lainausaika) AS otto,
    date_trunc('minute'::text, lainaus.palautus) AS palautus
   FROM auto
     JOIN lainaus ON auto.rekisterinumero::text = lainaus.rekisterinumero::text
     JOIN lainaaja ON lainaus.hetu = lainaaja.hetu
  ORDER BY auto.rekisterinumero, lainaus.lainausaika DESC;

ALTER TABLE public.autoittain
    OWNER TO postgres;
COMMENT ON VIEW public.autoittain
    IS 'Ajopäiväkirja autokohtaisesti käänteisessä aikajärjestyksessä eli uusimmat lainaukset ensin.';

GRANT SELECT ON TABLE public.autoittain TO autolainaus;
GRANT ALL ON TABLE public.autoittain TO postgres;

```
# VAPAANA:
```sql
-- View: public.vapaana

-- DROP VIEW public.vapaana;

CREATE VIEW public.vapaana
AS
   SELECT rekisterinumero,
    merkki,
    malli,
    automaatti,
    henkilomaara
   FROM auto
   WHERE auto.kaytettavissa = TRUE AND NOT (rekisterinumero::text IN ( SELECT ajossa.rekisterinumero
           FROM ajossa))
   ORDER BY rekisterinumero;

ALTER TABLE public.vapaana
    OWNER TO postgres;

GRANT SELECT ON TABLE public.vapaana TO autolainaus;
GRANT ALL ON TABLE public.vapaana TO postgres;
```

![javaw_ZEXnEmTYMN](https://github.com/user-attachments/assets/89fbfb96-29a9-41bf-badd-fcc06c5e041f)

# Toimenpiteet käyttöliittymän asennuksen jälkeen.
Kun sovellus on asennettu joko asennusohjelman avulla ja pakatusta tiedostosta, käyttöjälle on annettava oikeudet asennustiedostoon `settings.json` ja auton kuvaan `currentCar.png` Jos asennus tehdään `Program Files`-hakemistoon käyttöoikeusmuutos tarvitaan. Jos asennus tehdään käyttäjän profiiliin kuuluvaan hakemistoon oikeuspäivtystä ei tarvita.


```sql
-- Table: public.siirto

-- DROP TABLE IF EXISTS public.siirto;

CREATE TABLE IF NOT EXISTS public.siirto
(
    rekisterinumero character varying(7),
    merkki character varying(30),
    malli character varying(30),
    tarkoitus character varying(30),
    hetu character varying(11,
    etunimi character varying(50),
    sukunimi character varying(50),
    otto timestamp without time zone,
    palautus timestamp without time zone
)

ALTER TABLE IF EXISTS public.siirto
    OWNER to postgres;
```
Näkymän tiedot saadaan kopioitua tähän tauluunb seuraavan SQL-skriptin avulla:

```sql
INSERT INTO public.siirto (SELECT * FROM public.ajopaivakirja)
```
Taulun tiedot saadaan vietyä `csv`-tiedostoon PGAdmin ohjelman `Tools - Export`-toiminno avulla. 