# definition
une socket permet de créer un point d'entrée/sortie pour les communications de programme a travers le réseaux.

# création
```C
    #include <sys/types.h>
    #include <sys/socket.h>
    int socket(int domain, int type, int protocol);
```
## détails
>lire man 2 socket

### description des 3 parametres : 
#### domain : c'est le choix de la _famille de protocol_

generalement on voit : 

       AF_UNIX, AF_LOCAL   Local communication              unix(7)
       AF_INET             IPv4 Internet protocols          ip(7)

et peut etre un jour ?

       AF_INET6            IPv6 Internet protocols          ipv6(7)

#### type

pour nos premiers exemple nous n'utiliserons que celui ci 

       SOCK_STREAM     Provides sequenced, reliable, two-way, connection-based byte streams.  An out-of-band data transmission mechanism may be supported.                                    

#### protocol

d'après le man il n'existe souvent qu'un protocol dans une famille de protocol, c'est pourquoi l'on voit souvent 0.

### exemple
Définition des variables nécessaires a l'utilisation d'une socket :  
>je mettrais au feminin apres, je ne sais pas faire de rechercher remplacer dans un navigateur web

* identifiant de la socket _mon_socket_ 
* structure necessaire a l'etablissement d'une connexion _server_ 
* buffer pour transporter les échanges _reponse_server_

```C
    int mon_socket;
    struct sockaddr_in server;
    char *message, reponse_server[2000];
```

* structure de _server_

```C 
    server.sin_addr.s_addr = inet_addr("172.17.0.41");
    server.sin_family = AF_INET;
    server.sin_port = htons(80);
```

* création de la socket _mon_socket_

```C
    mon_socket = socket(AF_INET , SOCK_STREAM , 0);

    if (mon_socket == -1) {
      printf("impossible de creer ton socket de merde");
    }
```

>je mettrais tt au feminin lorsque j'aurais un vrai éditeur. J'ai toujours dis un socket alors que c'est plutôt une socket...

* [man connect](http://manpages.debian.org/cgi-bin/man.cgi?query=connect&sektion=2&apropos=0&manpath=Debian%208%20jessie&locale=fr)
* [man socket](http://manpages.debian.org/cgi-bin/man.cgi?query=socket&apropos=0&sektion=2&manpath=Debian+8+jessie&format=html&locale=fr)
* [man read](http://manpages.debian.org/cgi-bin/man.cgi?query=read&apropos=0&sektion=0&manpath=Debian+8+jessie&format=html&locale=fr)
* [man write](http://manpages.debian.org/cgi-bin/man.cgi?query=write&apropos=0&sektion=0&manpath=Debian+8+jessie&format=html&locale=fr)
* [man close](http://manpages.debian.org/cgi-bin/man.cgi?query=close&apropos=0&sektion=0&manpath=Debian+8+jessie&format=html&locale=fr)