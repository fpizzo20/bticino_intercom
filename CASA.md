# Fork "casa" di k-the-hidden-hero/bticino_intercom

Base: tag upstream `v2.0.4` (identica al codice installato in HA prima del fork). Modifiche:

- `casa1`: `SCAN_INTERVAL` di `select.py` (non disturbare) e `switch.py` (modalità studio) da 30 s a 10 min.
  Ogni aggiornamento è una chiamata all'API Netatmo; insieme all'integrazione `netatmo` (termostati
  sullo stesso account) si arrivava al limite (`429 API limit exceeded`) e i termostati restavano
  non disponibili per ore. Chiamate, eventi e serratura arrivano in push e non cambiano; dopo un
  comando dalla UI lo stato viene riletto subito. Cambi fatti dall'app BTicino si vedono entro 10 min.
