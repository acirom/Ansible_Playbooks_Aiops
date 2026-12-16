# Ansible Playbooks AIOps

Playbook per la remediation automatica di alert su OpenShift, invocati dall'orchestrator AIOps (tramite AAP). Ogni playbook agisce solo sui namespace consentiti (`allowed_namespaces`, default `aiops-demo`) e prima di modificare qualcosa verifica precondizioni e limiti. Se una precondizione non è soddisfatta, fallisce con un messaggio specifico senza toccare il cluster.

**Stato: tutti i playbook sono da testare sul cluster.**

## Convenzioni

- Namespace di destinazione sempre in `k8s_namespace`.
- I playbook che aumentano un valore (memoria, CPU, repliche, PVC, maxReplicas) rifiutano valori uguali o inferiori all'attuale.
- Dove serve, attendono il completamento dell'operazione prima di terminare.
- Gli errori di validazione hanno messaggi distinti per parametro mancante, valore non valido o precondizione non soddisfatta.

## Playbook

| Alert | Playbook | Cosa fa | Parametri |
|---|---|---|---|
| High CPU Usage | `cpu_increase.yml` | Aumenta le repliche del Deployment. Rifiuta se c'è un HPA che lo gestisce. | `k8s_namespace`, `deployment`, `replicas` |
| High Memory Usage | `memory_increase.yml` | Aumenta il memory limit di un container (in Mi). Rifiuta se non c'è un limit attuale. | `k8s_namespace`, `deployment`, `container`, `memory_limit_mi` |
| PVC Almost Full | `pvc_expand.yml` | Espande il PVC (in Gi) e attende il completamento. Richiede StorageClass con espansione abilitata. | `k8s_namespace`, `pvc_name`, `new_size_gi` |
| Pod CrashLoopBackOff | `deployment_restart.yml` | Rollout restart di un Deployment e attesa del completamento. | `k8s_namespace`, `deployment` |
| Replicas Unavailable | `replicas_restore.yml` | Riporta le repliche al valore desiderato (parametro o annotazione `aiops/desired-replicas`). Rifiuta se c'è un HPA. | `k8s_namespace`, `deployment`, `desired_replicas` (opz.) |
| Application Not Responding | `application_restart.yml` | Rollout restart di Deployment, StatefulSet o DaemonSet. | `k8s_namespace`, `workload`, `workload_kind` (opz., default Deployment) |
| High CPU Throttling | `cpu_limit_increase.yml` | Aumenta il CPU limit di un container (in millicore). Rifiuta se non c'è un limit attuale. | `k8s_namespace`, `deployment`, `container`, `cpu_limit_m` |
| HPA at Maximum Replicas | `hpa_adjust.yml` | Alza `maxReplicas` dell'HPA, solo se è davvero al massimo. | `k8s_namespace`, `hpa_name`, `new_max_replicas` |
| Pod Pending | `pending_pod_diagnose.yml` | Sola lettura: analizza eventi, PVC e quote e restituisce le cause probabili. Non modifica nulla. | `k8s_namespace`, `pod_name` |
| High Application Error Rate | `deployment_rollback.yml` | Ripristina una revisione precedente del Deployment (di default la precedente). | `k8s_namespace`, `deployment`, `revision` (opz.) |

## Note operative

- Riavvii e modifiche a limit di memoria o CPU ricreano i pod: possibile breve downtime, a seconda della strategia di update.
- `deployment_rollback.yml` annulla anche altre modifiche al template (limit, annotazioni) fatte dopo la revisione scelta.
- `pending_pod_diagnose.yml` non risolve il problema: l'esito va interpretato, non considerato una remediation.
- Il nome di un pod cambia a ogni ricreazione: `pod_name` può non esistere più al lancio.

## Setup locale

Richiede Linux, macOS o WSL2.

- Creare un virtualenv Python e installare le dipendenze: `pip install -r requirements.txt`
- Installare le collection: `ansible-galaxy collection install -r requirements.yml`
- Verificare un playbook: `ansible-playbook playbooks/<file>.yml --syntax-check`
- Eseguire contro un cluster, dopo `oc login`: `ansible-playbook playbooks/<file>.yml -e "k8s_namespace=aiops-demo ..."`

In AAP il Job Template usa una credenziale di tipo *OpenShift or Kubernetes API Bearer Token*, con un ServiceAccount a permessi minimi.
