
# Analyse des Protocoles Mail : SMTP, IMAP et POP3

---

## Introduction générale

Les protocoles mail **SMTP**, **IMAP** et **POP3** sont essentiels pour assurer l’envoi et la consultation des e-mails dans un environnement réseau.

---

## 1. SMTP - Analyse des étapes de l’échange

L’échange SMTP entre un client (192.168.0.12) et un serveur (192.168.0.5) se déroule comme suit :

1. **Établissement de la connexion TCP**  
   Le client établit une connexion TCP via un échange **SYN, SYN-ACK et ACK** (Paquets 85-87) pour initier la communication fiable sur le port **25**.

2. **Accueil du serveur**  
   Le serveur répond avec un message :  
   ```
   220 mail.woodytoys.lab ESMTP Postfix
   ```  
   Ce message confirme que le serveur est prêt pour l’échange.

3. **Présentation du client avec HELO**  
   Le client envoie :  
   ```
   HELO mail.woodytoys.lab
   ```  
   Le serveur répond : `250 OK`, indiquant que la commande est acceptée.

4. **Spécification des adresses**  
   - **Expéditeur** : `MAIL FROM: toto@woodytoys.lab` → Réponse : `250 2.1.0 Ok`.  
   - **Destinataire** : `RCPT TO: tutu@woodytoys.lab` → Réponse : `250 2.1.5 Ok`.

5. **Envoi du contenu**  
   La commande `DATA` démarre l’envoi :  
   ```
   Salut collègue
   .  
   ```  
   Le point seul (`.`) marque la fin du message. Le serveur répond :  
   ```
   250 2.0.0 Ok: queued as E96EDAC1B7
   ```

6. **Fermeture propre de la session**  
   Le client envoie la commande `QUIT`, et le serveur répond :  
   ```
   221 2.0.0 Bye
   ```

### Rôle des machines
- **Client SMTP (192.168.0.12)** : Envoie les commandes SMTP (`HELO`, `MAIL FROM`, `RCPT TO`, `DATA`).
- **Serveur SMTP (192.168.0.5)** : Répond aux commandes et traite les messages en les mettant en file d’attente.

### Champs d'en-tête SMTP
- **MAIL FROM** : Adresse de l’expéditeur (ex. `toto@woodytoys.lab`).
- **RCPT TO** : Adresse du destinataire (ex. `tutu@woodytoys.lab`).
- **DATA** : Contenu du message à transmettre.
- **QUIT** : Instruction pour fermer la connexion.

![capture 1](https://github.com/user-attachments/assets/ab67214b-e68d-4fb5-92e9-4b0f5aed3299)

![secondaire capture SMTP](https://github.com/user-attachments/assets/30079c13-1e3a-4b35-8f27-9ebdede253f0)

---

## 2. IMAP - Analyse des étapes de l’échange

L’échange IMAP entre le client (192.168.0.8) et le serveur (192.168.0.5) suit ces étapes :

1. **Connexion initiale**  
   Le client se connecte et reçoit un message d’accueil :  
   ```
   OK [CAPABILITY IMAP4rev1 SASL-IR LOGIN-REFERRALS ...] Dovecot (Ubuntu) ready.
   ```

2. **Authentification**  
   Le client utilise :  
   ```
   AUTHENTICATE PLAIN
   ```  
   Après validation des informations, le serveur répond :  
   ```
   OK Logged in
   ```

3. **Sélection de la boîte de réception**  
   Le client envoie :  
   ```
   SELECT "INBOX"
   ```  
   Le serveur confirme l’accès à la boîte avec :  
   ```
   OK [READ-WRITE] Select completed
   ```

4. **Consultation des messages**  
   Le client peut désormais lister ou consulter les messages, ce qui n’est pas illustré dans cette trace.

5. **Fermeture de la session**  
   Le client envoie :  
   ```
   LOGOUT
   ```  
   Le serveur confirme avec :  
   ```
   OK Logout completed
   ```

### Rôle des machines
- **Client IMAP (192.168.0.8)** : Envoie les commandes IMAP (`AUTHENTICATE`, `SELECT`, `LOGOUT`) pour accéder aux e-mails.
- **Serveur IMAP (192.168.0.5)** : Répond aux commandes et permet la consultation des messages.

### Champs d'en-tête IMAP
- **CAPABILITY** : Liste des fonctionnalités disponibles sur le serveur.
- **AUTHENTICATE PLAIN** : Authentification de l’utilisateur.
- **SELECT "INBOX"** : Commande pour ouvrir la boîte de réception.
- **LOGOUT** : Fermeture propre de la session IMAP.

![imap capture](https://github.com/user-attachments/assets/0137a86f-4ba0-48bf-a5d9-f23ed0a4aef3)
---

## 3. POP3 - Analyse des étapes de l’échange

L’échange POP3 entre le client (192.168.0.12) et le serveur (192.168.0.5) est séquentiel :

1. **Connexion initiale**  
   Le serveur répond dès la connexion :  
   ```
   +OK Dovecot (Ubuntu) ready.
   ```

2. **Authentification**  
   - **USER** : Le client s’identifie avec :  
     ```
     USER toto
     ```  
     Réponse serveur : `+OK`.  
   - **PASS** : Le mot de passe est transmis :  
     ```
     PASS toto
     ```  
     Réponse serveur : `+OK Logged in.`

3. **Liste des messages**  
   Le client utilise la commande `LIST` pour afficher les e-mails disponibles :  
   ```
   LIST
   ```  
   Le serveur répond :  
   ```
   +OK 0 messages
   ```

4. **Fermeture de la session**  
   Le client envoie :  
   ```
   QUIT
   ```  
   Réponse serveur :  
   ```
   +OK Logging out.
   ```

### Rôle des machines
- **Client POP3 (192.168.0.12)** : Envoie les commandes POP3 (`USER`, `PASS`, `LIST`, `QUIT`).
- **Serveur POP3 (192.168.0.5)** : Authentifie l’utilisateur et fournit la liste des messages.

### Champs d'en-tête POP3
- **USER** : Identifiant de l’utilisateur.
- **PASS** : Mot de passe pour l’authentification.
- **LIST** : Commande pour lister les e-mails disponibles.
- **QUIT** : Fermeture de la session POP3.

![capture pop](https://github.com/user-attachments/assets/082e8670-cf62-416d-9ee2-6bc8a8ef48aa)

![capture pooop](https://github.com/user-attachments/assets/661480bf-83c2-4435-8564-7ca3638b2790)
---

## 4. Comparaison des protocoles transport utilisés

- **SMTP** : Utilise **TCP** sur le port **25** pour assurer une transmission fiable des e-mails entre client et serveur.  
- **IMAP** : Utilise **TCP** sur le port **143** pour maintenir une synchronisation des messages entre client et serveur.  
- **POP3** : Utilise **TCP** sur le port **110** pour transférer les e-mails vers le client tout en assurant leur téléchargement complet.

**Justification** : Le protocole **TCP** est indispensable dans les trois cas pour garantir la fiabilité et l’intégrité des données, ce qui est critique dans la transmission et la consultation des e-mails.

---

## 5. Schéma global des échanges SMTP, IMAP et POP3

```
[Client] ----> Connexion TCP ----> [Serveur]

SMTP :
   HELO | MAIL FROM | RCPT TO | DATA ----> Envoi des e-mails ----> QUIT
IMAP :
   CAPABILITY | AUTHENTICATE | SELECT INBOX ----> Consultation des e-mails ----> LOGOUT
POP3 :
   USER | PASS | LIST ----> Téléchargement des e-mails ----> QUIT
```

---

## Conclusion

Cette analyse montre les étapes des protocoles **SMTP**, **IMAP** et **POP3**, depuis l’établissement de la connexion jusqu’à la fermeture des sessions. Chaque protocole joue un rôle distinct : **SMTP** pour l’envoi, **IMAP** pour la consultation en ligne, et **POP3** pour la récupération des messages en local. Le choix de **TCP** garantit une communication fiable, indispensable au bon fonctionnement des services mail.
