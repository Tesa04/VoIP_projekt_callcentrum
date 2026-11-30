# VoIP I – Call centrum na Asterisku

**Autoři:** Matouš Těšínský, Jan Theuer  
**Téma:** Call centrum na Asterisku (strategie fronty `ringall` / `leastrecent` / `fewestcalls` × počet agentů × hloubka IVR)

## Odkazy k projektu
- **Webová dokumentace (GitHub Pages):** https://tesa04.github.io/VoIP_projekt_callcentrum/
- **GitHub repozitář:** https://github.com/Tesa04/VoIP_projekt_callcentrum
- **Záložní demo video (YouTube):** https://youtu.be/eiMwUrYzUNs

## Struktura archivu
- `config/` – konfigurační soubory Asterisku (`pjsip.conf`, `queues.conf`, `extensions.conf`)
- `mereni/` – naměřená data (`queue_log.txt`, `cdr_master.csv`, `mereni_sip.pcap`, `tabulka_cekacich_dob.xlsx`)
- `docs/` – zdrojové soubory webové dokumentace a vygenerované grafy
