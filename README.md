# K3s Klastri Ansible Automatiseerimine

Ansible playbook kõrgkäideldava K3s Kubernetes klastri paigaldamiseks koos täieliku tarkvaravirna ja koormuse tasakaalustamisega füüsilisele või virtuaalmasinate infrastruktuurile.

---
 
## Sõlmegrupid

| Grupp           | Roll                                          |
|-----------------|-----------------------------------------------|
| `k3s_lb`        | HAProxy + Keepalived koormuse tasakaalustajad |
| `k3s_masters`   | K3s juht sõlmed                               |
| `k3s_workers`   | K3s töötajasõlmed                             |
| `k3s_storage`   | K3s andmehaldussõlmed                         |
| `k3s_jump`      | Helmi paigaldushost, kubeconfigi ligipääs     |
| `k3s_cluster`   | Mugavusgrupp kõigile klastrisõlmedele         |


---

## Repositooriumi struktuur

```
.
├── inventory.ini                  # Hostide inventar ja IP-aadressid
├── kube_test.yml                  # Playboki peamine käivituspunkt
├── secrets.yml                    # Tundlikud muutujad (ei lisata gitti)
│
├── host_vars/
│   ├── kubernetes-haproxy01.yml   # lb1: Keepalived MASTER, prioriteet 110
│   └── kubernetes-haproxy02.yml   # lb2: Keepalived BACKUP
│
└── roles/
    └── kubernetes/
        ├── vars/
        │   └── main.yml           # Kõik versioonid ja klastri-ülesed muutujad
        │
        ├── tasks/
        │   ├── main.yml           # Käivituspunkt; jagab ülesanded sõlmegrupi järgi
        │   ├── haproxy.yml        # HAProxy + Keepalived seadistus LB sõlmedele
        │   ├── k3s_server.yml     # K3s juhtimistasandi paigaldus ja klastri init
        │   ├── k3s_worker.yml     # K3s agendi paigaldus töötaja/salvestus sõlmedele
        │   └── k3s_jump.yml       # Helmi paigaldus + kõik Helmi maakaartide paigaldused
        │
        ├── handlers/
        │   └── main.yml           # Teenuse taaskäivitamise käitlejad
        │
        └── templates/
            ├── haproxy/
            │   ├── haproxy.cfg.j2        # HAProxy konfiguratsioon
            │   └── keepalived.conf.j2    # Keepalived VIP konfiguratsioon
            ├── kubernetes/
            │   ├── k3s-cluster-init.service.j2  # Esimene master (klastri init)
            │   ├── k3s-master.service.j2         # Järgmised masterid
            │   └── k3s-agent.service.j2          # Töötaja/salvestus agendi teenus
            ├── metallb.yml.j2            # MetalLB IP aadressipool
            └── helm/
                ├── certmanager/ # Certmanager konfig failid
                │   └── azure-issuer.yaml.j2 
                ├── traefik/ # Traefik konfig failid
                │   ├── values.yaml.j2
                │   └── certificate.yaml.j2
                ├── rancher/ # Rancher konfig failid
                │   ├── values.yaml.j2
                │   ├── certificate.yaml.j2
                │   └── ingressroute.yaml.j2
                └── longhorn/ # Longhorn konfig failid
                    ├── values.yaml.j2
                    └── ingressroute.yaml.j2
```
