MUNGE supports the following methods for authenticating the UID and GID of a client:

* **AUTH\_METHOD\_GETPEEREID**  
  *(AIX 5.2-ML4, Darwin, FreeBSD 4.6, NetBSD 5.0, OpenBSD 3.0)*  

  The server uses `getpeereid()` to determine the identity of the client connected across the Unix domain socket.

* **AUTH\_METHOD\_GETPEERUCRED**  
  *(SunOS 5.10)*  

  The server uses `getpeerucred()` to determine the identity of the client connected across the Unix domain socket.  The client's UID and GID are then obtained via `ucred_geteuid()` and `ucred_getegid()`.

* **AUTH\_METHOD\_SO\_PEERCRED**  
  *(Linux)*  

  The server uses the `SO_PEERCRED` socket option to determine the identity of the client connected across the Unix domain socket.  The client's UID and GID are then obtained from the `ucred` struct returned by `getsockopt()`.

* **AUTH\_METHOD\_LOCAL\_PEERCRED**  
  *(Darwin, FreeBSD, GNU/kFreeBSD)*  

  The server uses the `LOCAL_PEERCRED` socket option to determine the identity of the client connected across the Unix domain socket.  The client's UID and GID are then obtained from the `xucred` struct returned by `getsockopt()`.

* **AUTH\_METHOD\_RECVFD\_MKFIFO**  
  *(Irix, SunOS)*  

  The server creates a unique FIFO special file via `mkfifo()` and sends a request to the client for it to pass an open file descriptor back across this FIFO.  The client creates a unique file and sends the open descriptor using the `I_SENDFD` `ioctl()`, whereby the server receives it using the `I_RECVFD` `ioctl()`.  The identity of the client is then obtained from the `strrecvfd` struct used to receive the file descriptor.

* **AUTH\_METHOD\_RECVFD\_MKNOD**  
  *(AIX)*  

  The server creates a unique STREAMS-based pipe via `mknod()` and sends a request to the client for it to pass an open file descriptor back across this pipe.  The client creates a unique file and sends the open descriptor using the `I_SENDFD` `ioctl()`, whereby the server receives it using the `I_RECVFD` `ioctl()`.  The identity of the client is then obtained from the `strrecvfd` struct used to receive the file descriptor.  The server **requires root privileges** in order to create this pipe.
