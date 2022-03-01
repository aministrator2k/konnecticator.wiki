1. Konnecticator reads directly from connect topics to build the latest state (offset, status) of the workers into its internal state store.
1. It also writes to offsets topic if an offset adjustment is requested by the user.
1. These functionalities are exposed through web api interface.
1. Event dispatcher distributes the updates to all clients using web sockets.

![image](https://user-images.githubusercontent.com/8978898/156082879-6afcd6df-dade-46e1-b69a-670069fb78db.png)

