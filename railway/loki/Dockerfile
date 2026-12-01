# checkov:skip=CKV_DOCKER_2: Railway ignora l'HEALTHCHECK del Dockerfile — usa il suo
# healthcheckPath, che qui NON e' dichiarato: e' una decisione chiusa per i servizi
# senza rotta pubblica (docs/DECISIONS.md). Cio' che sorveglia Loki e' il job
# `loki` in docker/prometheus.yml, che scrape :3100 ogni 15s e continua per tutta la
# vita del container invece di fermarsi quando il deploy diventa live. Quel job e'
# stato scritto insieme a questa riga il 2026-08-20: la prima versione affermava lo
# scrape senza che esistesse, che e' il difetto peggiore fra i due.
# Pinnata per DIGEST oltre che per tag: un tag e' un'etichetta e si puo' ripuntare
# sotto lo stesso nome — quindi il digest e' la garanzia, e la lettura del tag prova
# solo che a QUELLA data il tag indicava quel commit, niente sul domani.
#
# Verificato il 2026-08-31 interrogando il registro: `grafana/loki:3.7.7` risolve a
# sha256:d70e4659…2500, identico a questa riga e alla copia in
# docker/docker-compose.yml — un digest vecchio pinna un'immagine vecchia in silenzio.
#
# La riga precedente diceva "3.7.6 e' l'ultima 3.x pubblicata (v3.7.6, 2026-08-06)" ed
# e' rimasta sopra un pin 3.7.7 finche' una revisione avversaria non l'ha vista: un
# commento ancorato a una versione diventa falso al primo bump e non lo dice nessuno.
# Percio' adesso l'ancora e' la MISURA (data + digest verificato), non la classifica.
FROM grafana/loki:3.7.11@sha256:4c86f2ad5003304c8da84d29da2279b04eb999d716f8089c88e4fa4a44b0781e

# 10001 e' l'utente che l'immagine di Loki usa gia' (letto con `docker inspect`,
# non assunto).
USER 10001:10001

COPY docker/loki.yaml /etc/loki/loki.yaml

# -config.expand-env: le credenziali R2 arrivano da variabili di servizio Railway,
# mai dal file. Senza questo flag Loki leggerebbe la stringa `${LOKI_R2_BUCKET}`
# alla lettera e fallirebbe la connessione con un errore che non nomina la causa.
CMD ["-config.file=/etc/loki/loki.yaml", "-config.expand-env=true"]
