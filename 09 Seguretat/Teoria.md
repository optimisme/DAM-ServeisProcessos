## Autenticació SSH mitjançant claus

Per poder accedir a un servidor remot sense introduir la contrasenya de l'usuari, cal copiar-hi la nostra clau pública:

```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub usuari@servidor
```

Si el servidor SSH utilitza un port diferent del 22:

```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub -p 2222 usuari@servidor
```

Aquesta comanda:

- Demana la contrasenya de l'usuari remot.
- Copia la clau pública al fitxer `~/.ssh/authorized_keys` del servidor.
- Permet autenticar-se posteriorment mitjançant la clau privada.

Un cop copiada, podem accedir al servidor amb:

```bash
ssh usuari@servidor
```

Si volem especificar explícitament la clau privada:

```bash
ssh -i ~/.ssh/id_rsa usuari@servidor
```

**La clau privada no es transmet mai al servidor.** El client SSH demostra criptogràficament que està en possessió de la clau privada corresponent a la clau pública autoritzada.