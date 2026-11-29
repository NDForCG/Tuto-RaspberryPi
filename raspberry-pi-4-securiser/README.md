# Tutoriel Raspberry Pi n°9 : sécuriser son Raspberry Pi 4 (clé SSH, pare-feu ufw, fail2ban)

Les commandes et fichiers de la vidéo, à copier. Il te faut un Raspberry Pi accessible en SSH (voir le tutoriel n°1, `raspberry-pi-4-demarrage-headless`).

**Niveau de validation** : toutes les commandes et leurs sorties ont été **essayées pour de vrai sous Ubuntu 24.04** (OpenSSH 9.6, ufw 0.36, fail2ban 1.0.2) dans un conteneur : robot qui échoue, `ssh-keygen`, `ssh-copy-id`, droits `777` refusés, mot de passe coupé, `ufw`, ban de l'adresse du robot puis `unbanip`. Le tutoriel **n'a pas été essayé sur un vrai Raspberry Pi** (Raspberry Pi OS). Différences à connaître : (1) sur Raspberry Pi OS récent, le journal des connexions est dans le journal systemd (`journalctl -u ssh`) et non dans `/var/log/auth.log` ; fail2ban lit alors ce journal par défaut ; (2) dans le conteneur, le pare-feu n'a pas pu être testé contre une vraie connexion distante (la boucle locale est toujours autorisée) : le blocage « on s'enferme dehors » est décrit, pas montré. L'adresse du robot (`203.0.113.45`) est une adresse d'exemple.

## En images (captures de la vidéo)

![La clé SSH fabriquée avec ssh-keygen](images/cle-ssh.png)
![ufw actif : le port 22 autorisé](images/ufw.png)
![fail2ban a banni l'adresse du robot](images/fail2ban.png)

## 0. Voir les robots (sur le Pi)

```bash
sudo grep "Failed password" /var/log/auth.log | tail -n 6
journalctl -u ssh | grep Failed        # si auth.log n'existe pas
```

## 1. La clé SSH (sur ton ordinateur)

```bash
ssh-keygen -t ed25519 -C "nabil@pc"
ssh-copy-id pi@raspberrypi.local
ssh pi@raspberrypi.local hostname      # sans mot de passe
```

**Piège 2** : si le dossier `~/.ssh` du Pi a des droits trop ouverts (ex. `777`), le Pi refuse la clé (`Permission denied`) et le journal dit `Authentication refused: bad ownership or modes`. Correction, sur le Pi :

```bash
chmod 700 ~/.ssh
```

## 2. Couper le mot de passe (sur le Pi) — après avoir testé la clé, avec une 2e fenêtre ouverte

```bash
sudo nano /etc/ssh/sshd_config.d/00-securite.conf
```

Contenu : [`00-securite.conf`](00-securite.conf).

```bash
sudo sshd -t                           # aucun message = syntaxe correcte
sudo systemctl reload ssh
ssh -o PubkeyAuthentication=no pi@raspberrypi.local   # doit répondre : Permission denied (publickey).
```

## 3. Le pare-feu ufw (sur le Pi)

**Piège 1** : ne jamais faire `ufw enable` avant `ufw allow ssh` : le pare-feu refuse ta propre connexion.

```bash
sudo apt install ufw
sudo ufw status                        # Status: inactive
sudo ufw allow ssh                     # ouvre le port 22 AVANT d'activer
sudo ufw enable
sudo ufw status verbose
sudo ufw allow 80/tcp                  # si tu héberges un site (tutoriel n°2)
sudo ufw status numbered
```

## 4. fail2ban (sur le Pi)

```bash
sudo apt install fail2ban
sudo nano /etc/fail2ban/jail.local
```

Contenu : [`jail.local`](jail.local).

```bash
sudo fail2ban-client status            # Jail list : sshd
sudo fail2ban-client status sshd       # Currently banned, Banned IP list
sudo fail2ban-client set sshd unbanip ADRESSE   # si tu te bannis par erreur
```

**Piège 3** : `Number of jail: 0` → lis `tail /var/log/fail2ban.log`. Dans le conteneur : `Backend 'systemd' failed to initialize due to No module named 'systemd._journal'` ; réglé avec `backend = polling` et `logpath = /var/log/auth.log` (voir `jail.local`).
