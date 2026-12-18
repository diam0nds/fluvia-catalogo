# Fluvia - catalogo generato da scraper-fluvia

File statici generati dallo scraper personale `scraper-fluvia` e pubblicati per l'uso con Fluvia:

- `catalogo.json` - catalogo JSON (Film, Serie TV, Canali italiani, Canali stranieri, Eventi live).
- `catalogo.m3u` - playlist M3U dei soli flussi diretti (HLS/DASH/MP4/ffmpeg_link), senza resolver né AceStream.

Build predefinita filtrata: `Canali italiani` contiene `MEDIASET PLAY`, `ITALY REGIONALS` e `ITALY SPORTS`; `Eventi live` solo `LAST MINUTE` con flussi diretti e `amstaff` liberi; `Canali stranieri` esclude le voci con etichette `[Geo-blocked]`/`[Not 24/7]`. Le altre sezioni italiane (ITALY EPG, SKY, SKY (M3U8), ITA DADDY, ITA ESTERO, NEWS, GRANDE FRATELLO) restano generabili solo in locale con `--only <id>`. I flussi diretti di `ITALY REGIONALS`/`ITALY SPORTS` possono essere non disponibili o non aggiornati: la disponibilità non è garantita.

Nessuna chiave, token o credenziale è contenuta in questi file: i film e le serie Movie Club usano i resolver nativi di Fluvia (`scws2@@`, `seriesc@@`) che ricostruiscono il flusso a runtime. I link Internet Archive puntano a file MP4 pubblici; diritti e disponibilità vanno verificati sulle schede dei singoli titoli.

Uso personale. Le fonti pubbliche (iptv-org, JSON pubblici MandraKodi, Internet Archive) possono cambiare o non essere disponibili.
