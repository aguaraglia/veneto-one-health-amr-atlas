# Ambito pubblico del Veneto One Health AMR Atlas

Edizione `ven_amr_atlas`, pubblicata da Codex Vitae ETS. Il runtime carica soltanto le fonti `public_approved`.

La base pubblica comprende:

- confini ISTAT generalizzati al 1 gennaio 2026, già in UTF-8: 560 comuni, 7 province (la Venezia è Città metropolitana) e la regione;
- sei indicatori AR-ISS 2024 aggregati per il Veneto (sangue e liquor), con numerosità, percentuale, IC 95% e copertura regionale del 71,6%; nessun downscaling;
- AIFA Open Data 2024, antibatterici J01, CC BY 4.0: convenzionata 3.631.895 confezioni e 30.423.961 euro; acquisti diretti 1.813.872 confezioni e 16.512.258 euro. Consumo, non resistenza e non DDD;
- poligono della Laguna di Venezia da OpenStreetMap (relation 3049430), ODbL 1.0, © OpenStreetMap contributors;
- sei strutture sanitarie nominate, georiferite con Nominatim (ODbL);
- 47 studi con collegamento territoriale esplicito al Veneto (selezione del 19 novembre 2026, più PMID 43106727 l'11 dicembre 2026), nei sei layer di evidenza. PMID 43106727 entra solo come conteggio di isolati (12 da suini in Veneto, 2002-2023, di cui 8 ST123): i tassi di resistenza del paper sono nazionali (Italia vs Spagna), la provenienza regionale deriva dai metadati NCBI BioSample (`geo_loc_name`) citati nella Data Availability, e 14 isolati italiani non hanno regione dichiarata. Il segnaposto indica dove è stato condotto lo studio, non una prevalenza. Le aree senza segnaposto sono nessuna evidenza pubblicata, non resistenza zero.

Non sono pubblicati il cruscotto MIC dell'IZSVe, i report ReSolVe/ULSS sul consumo veterinario, il PDF OsMed regionale 2024 e la sintesi PPS-3 2022: licenza di riuso non esplicita. Vedi `EXCLUDED_SOURCES.md`. Non ci sono record individuali, identificativi di paziente o campione, né coordinate di aziende, canili o rifugi.
