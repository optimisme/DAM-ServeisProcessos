## Seguretat

L’encriptació de **clau pública (asimètrica)** funciona amb **dues claus diferents però matemàticament relacionades**:

* **Clau pública** → es pot compartir amb tothom
* **Clau privada** → només la coneix el propietari

### Funcionament

1. Si vols enviar un missatge a algú:

   * Encriptes el missatge amb la **seva clau pública**
   * Només ell el podrà desencriptar amb la **seva clau privada**

2. Si vols signar un missatge:

   * El signes amb la **teva clau privada**
   * Qualsevol pot verificar la signatura amb la **teva clau pública**

---

## 📂 Directoris habituals de claus RSA (Linux / macOS)

Quan generes claus amb:

```bash
ssh-keygen -t rsa
```

Normalment es guarden a:

```
~/.ssh/
```

### Fitxers típics:

| Fitxer            | Contingut                                |
| ----------------- | ---------------------------------------- |
| `id_rsa`          | 🔐 Clau privada                          |
| `id_rsa.pub`      | 🔓 Clau pública                          |
| `authorized_keys` | Claus públiques autoritzades per accedir al compte d'usuari de la màquina actual mitjançant connexions remotes. |
| `known_hosts`     | Claus públiques dels servidors remots als quals ens hem connectat i que hem acceptat com a fiables. |

---


## Important

* **La clau privada mai s’ha de compartir**
* Normalment té permisos 600:

  ```
  chmod 600 id_rsa
  ```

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