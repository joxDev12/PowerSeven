# Validation

`preflight` è un controllo read-only locale, senza provisioning e senza
connessioni alle VM. Usa Python standard library e PyYAML se disponibile.

Controlla YAML/JSON, riferimenti al grafo, IP/CIDR, secret inline, decisioni
aperte, cicli, DNS, porte, risorse VM e separazione Azure/local. Verifica
inoltre pin/versione CP4, wrapper/payload allowlist, firewall `DOCKER-USER`,
read-only Check, gate sui servizi con input mancanti e `docker compose config`
con soli placeholder.

Dalla radice del repository, con Python 3 e PyYAML installato:

```bash
bash -n iac/linux/bootstrap.sh
python3 iac/validation/preflight
python3 iac/service-control/validate.py
```

Gli stessi comandi sono definiti nella CI. Il controllo Compose valida la configurazione senza avviare container; se Docker CLI non è disponibile, il preflight lo segnala come non eseguito. Questi controlli non convalidano il rebuild live.

Pipeline di accettazione prevista:

```text
preflight -> VM definitions -> OS bootstrap -> Ansible syntax/check
          -> Compose config -> acceptance plan
```
