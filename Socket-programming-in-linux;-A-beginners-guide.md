# Socket Communication in Linux

Sockets are the two way communication end points in linux. Here we would get an introduction for creating a simple client and server based on TCP sockets. First of all, lets get to know how cllient and server works. 330px-Chademo-combo2-iec-type-2-connectors-side-by-side

A clients working sequence would be like:

    Create a socket
    Connect to the socket using server address struct
    send or recv data

But servers working sequence will be a bit different

    Create a socket
    Bind the socket to server address and port number
    listen to the socket
    Accept the incoming connections
    send or recieve data

We should be using the following  header files in our client and server code

    sys/socket.h
    netinet/in.h

sys/socket.h has api for socket creation and handling we would be using the following functions from sys/socket.h.

    socket
    bind
    listen
    accept
    send
    recv

netinet/in.h will have headers for internet protocol family specific apis. We would be using a struct called sockaddr_in which is used to store the ip address of internet protocol family.

Inside the client code, the first step is creating a socket using a function called socket() by passing arguments AF_INET which used to create socket of type of internet family and SOCK_STREAM is used to create TCP based sockets. SOCK_DATAGRAM will be the UDP Counterpart of this argument. Next step is connecting the socket with a server of given ip address. For storing the server address, we will be using a struct called sockaddr_in. It has a field called sin_family where we will mention the address family which is AF_INTERNET here. and the same contains a field called sin_port which stores the port number to which it will be connectd. htons is a helper function which will change the port number integer into correct bit format which is used in sin_port. Here we will be using INADDR_ANY option in  sin_addr.s_addr feild of the same.

the following will be a rough client code

        struct sockaddr_in server_addr;
        //store the address of server to connect
	server_addr.sin_family = AF_INET;
	server_addr.sin_port = htons(9002);
	server_addr.sin_addr.s_addr = INADDR_ANY;

        //create a stream socket
	sock_fd  = socket(AF_INET,SOCK_STREAM,0);
        int status = connect(sock_fd, (struct sockaddr*)&server_addr, sizeof(server_addr));
	if(status == -1)
	{
		printf("unable to connect to the socket\n");
		sleep(2);
	}
	else
	{
		char buff[1024];
		recv(sock_fd, &buff,sizeof(buff),0);
		printf("recieved data: %s\n",buff);
	}

For the server, we will create the socket in the same way. and create the address struct with same values used in the client code. Up next we would be binding the address struct with the socket we have created, on to which the client will connect to. The server will stay idle and listen to incoming connections from clients. Listen functions second argument is the number of client connection which can be handled by the server at a time. Accept call accepts the incoming client connection to a new socket descriptor. Using which we will be sending data to the client.

A rough server code will be like this:

    char server_message[256] = "hello client from server!";
    int sock_fd;
    sock_fd = socket(AF_INET, SOCK_STREAM, 0);
    //define server address of this server
    struct sockaddr_in sock_addr;
    sock_addr.sin_family = AF_INET;
    sock_addr.sin_port = htons(9002);
    sock_addr.sin_addr.s_addr = INADDR_ANY;
    //bind the socket to the above ip and port
    bind(sock_fd, (struct sockaddr*)&sock_addr,sizeof(sock_addr));

    listen(sock_fd,5);
    int client_sock;
    client_sock = accept(sock_fd, NULL,NULL);
    send(client_sock, server_message, sizeof(server_message),0);
    printf("sent data to client");

## Improving the server for multithreaded client handling.

We can improve the server code using multithreading. We will create a thread to handle each client separately. This ensures concurrency of server for handling multiple clients. For implementing this, we will use pthread_create after each accept function success case. and the further handling of connection is done inside the thread.

The minimal connection handler thread could be as follows:

    void *connection_handler(void* arg)
    {
        char server_message[256] = "hello client from server!";
        printf("entered connection handler thread\n");
        int* client_socket = (int*) arg;
        send(*client_socket, server_message, sizeof(server_message),0);
    }

For communicating to multiple clients, we will keep an while loop and accept all the incoming connections

    pthread_t conn_thread;
    while(client_max_count--)
    {
        client_socket = accept(sock_fd, NULL,NULL);
        if (pthread_create(&conn_thread, NULL, connection_handler, (void *)&client_socket) )
        {
            perror("pthread_create");
            continue;
        }
    }

###  
### Footnotes

There are a lot of scope of improvisation in the code. Currently there are no error checks, no 2 way communication. Try adding these features, try a hands on with writing an http server and client which will help you understand how http works and how it uses the sockets internally. Understanding the protocol layer and internals should be the first priority.