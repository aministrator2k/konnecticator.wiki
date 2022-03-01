Konnecticator reads directly from connect topics to build the latest state (offset, status) of the workers into its internal state store.
It also writes to offsets topic if an offset adjustment is requested by the user.
These functionalities are exposed through web api interface.
Event dispatcher distributes the updates to all clients using web sockets.

![image](https://user-images.githubusercontent.com/8978898/156082203-59c81592-b680-4226-bf38-32264da932d4.png)
