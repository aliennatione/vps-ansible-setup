# VPS Setup Playbook

Playbook Ansible per configurare un VPS dall'inizio con servizi essenziali.

## Servizi Installati

- **SSH**: Configurazione sicura con autenticazione a chiave
- **Fail2ban**: Protezione contro attacchi brute force
- **UFW Firewall**: Firewall configurato con regole di base
- **Docker**: Containerizzazione pronta all'uso
- **Git**: Controllo versione
- **Utilità**: curl, wget, unzip, htop, vim, nano
- **Monitoraggio**: net-tools, iotop, nethogs
- **NTP**: Sincronizzazione orario
- **Log rotation**: Gestione automatica log

## Prerequisiti

```bash
# Installa Ansible
sudo apt update
sudo apt install ansible -y

# Copia la tua chiave SSH nel server
ssh-copy-id root@your-server-ip
```

## Utilizzo

1. **Modifica l'inventario**:
   ```bash
   vim inventory
   # Sostituisci "your-server-ip" con l'IP del tuo VPS
   ```

2. **Personalizza le variabili** (opzionale):
   ```bash
   vim vps-setup.yml
   # Modifica ssh_port, fail2ban_* o altre variabili
   ```

3. **Esegui il playbook**:
   ```bash
   ansible-playbook vps-setup.yml
   ```

## Configurazioni di Sicurezza

- **SSH**: Disabilitato login root, solo autenticazione a chiave
- **Firewall**: Solo porte SSH, HTTP, HTTPS aperte
- **Fail2ban**: Blocco automatico IP dopo 3 tentativi falliti

## Post-Installazione

1. **Verifica servizi**:
   ```bash
   ssh root@your-server-ip
   systemctl status ssh fail2ban ufw docker ntp
   ```

2. **Test Docker**:
   ```bash
   docker run hello-world
   ```

3. **Controlla log**:
   ```bash
   tail -f /var/log/auth.log
   tail -f /var/log/fail2ban.log
   ```

## Note Importanti

- Assicurati di avere accesso SSH prima di eseguire il playbook
- Il playbook disabilita l'autenticazione password per SSH
- Salva una copia della tua chiave SSH in un posto sicuro
- Testa sempre in un ambiente di sviluppo prima di usare in produzione