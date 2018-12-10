Prinsipper for utvikling og bruk av nasjonale profiler. Nasjonale profiler bestemmer praktiske krav til spesifiserte anvendelser. Prinsippene er ikke vedtatte og er under utvikling. 

<img src="https://github.com/HL7Norway/basisprofiler-r3/blob/master/Images/profilering-hierarki.PNG" alt="Hierarki FHIR-profiler i Norge" width="50%" />

_Figur: Nasjonale profiler (i grønt, eksempel std-Patient) arver fra basisprofiler. Navngivning er ikke bestemt ennå._

# Design

* Baserer seg på basisprofiler der dette finnes
* Delvis åpen, for å dekke generelle eller helt spesifikke behov avhengig av anvendelsen
* Bottom up
  * Obligatoriske attributter ([must support](https://www.hl7.org/fhir/conformance-rules.html#mustSupport)
  * Obligatoriske identifikatorer
  * Obligatoriske kodeverk
  * Obligatoriske extensions
* Engelsk skal brukespå tekniske elementer som attributter, extensions etc. Engelsk skal også benyttes for særnorske begreper hvis det finnes offisielle oversettelser, hvis ikke kan norsk benyttes. 

# Bruk
* Nasjonale profiler bør brukes så langt det er mulig for å sikre semantisk samhandlingsevne mellom systemer og virksomheter
* Hvis de finnes, bør nasjonale profiler benyttes som basis for ytterligere spesifiserte profiler. 

# Navngivning
TODO
