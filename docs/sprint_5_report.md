# Sprint 5 Report, Project Summary, and Project Retrospective

### Part A.1: CML Link Condition Parameters
![alt text](image.png)

### Part A.2: Wireshark Link Degradation Analysis
![alt text](image-1.png)

![alt text](image-2.png)

![alt text](image-5.png)

![alt text](image-7.png)

![alt text](image-6.png)

### Part A.3: Stateful Reconnection Console Logs
![alt text](image-11.png)
***Client1 disconnecting from the game and starting 60s grace period***
<br><br><br><br>
![alt text](image-12.png)
***Client2 informed of Client1 disconnect and about start of grace period***
<br><br><br><br>
![alt text](image-13.png)
***Server log indicating TCP EOF received from Client1 and holding the game state during the grace period***
<br><br><br><br>
![alt text](image-14.png)
***Client1 re-running the client.py code to reconnect, with successful reconnect message***
<br><br><br><br>
![alt text](image-15.png)
***Client2 informed that Client1 has reconnected and game is successfully resuming***
<br><br><br><br>
![alt text](image-16.png)
***Server log indicating succsesful reconnect of Client1 and game state being reloaded and resumed***
<br><br><br><br>

### Part B.1: Architecture Model Selection (Threads vs Selectors)
```text
For this project involving a Battleship game with two clients and a server I decided to use threads instead of selectors, and specifically the threading module in Python which provides a high level interface for creating and managing threads concurrently. 

There were a couple main reasons for choosing threads as a way to handle concurrency on the network. A primary reason is that threads provide a good way to block at an individual client level instead of at the server level which would freeze up server activity while waiting for a specific client to take action. While this might be less important for a game involving just two clients, threading still felt like the cleaner solution here for that reason.

The fact that Battleship only involves the two clients and a server was another important consideration for using threading. One of the downsides of threading is the high overhead it can incur compared to selectors, in fact this is probably considered the biggest downside of threading in general compared to a selector implementation. However with just two clients spawning two different threads for the server to manage, this ensures that the overhead of additional memory/OS resources needed will still be kept manageable. If the Battleship game scaled to involve many active clients at once that's where I would have considered something like a selector approach instead to manage hardware overhead.

Below I've included a list of the considerations and tradeoffs when comparing threading to selectors, and how each impacted the decision for the project.
```
**1. Resource Overhead:** As mentioned above, this was a main consideration when comparing threading and selectors. While threading requires significantly more overhead in terms of memory, OS resources, and hardware as the concurrency scales, for a Battleship project of this scale with just two clients, managing two threads was appropriate. By comparison for a game session involving many clients selector might be a better choice as a single thread can manage them concurrently via time slicing.

**2. Context Switching:** With threading context switching occurs with OS level context switches. By comparison a selector uses a single thread and switches context through time slicing. The switching is much more intensive and resource heavy for threading, where with each switching of a thread an entirely new state must be reloaded onto the program stack. By comparison with selectors the context switch through  time slicing occurs entirely within the application space (server.py and client.py) and does not involve low level stack swaps. For many threads this could be a nightmare, but again manageable for just the two client threads needed for Battleship.

**3. Synchronization Primitives:** Threading requires the use of synchronization primites like mutex locks and thread-safe queues. For this projefct lock tokens were used to ensure only one client thread had access to critical sections of code at one time to avoid race conditions regarding game state. By comparison selectors only have a single thread executing the entire time, doing away with the need for synchronization primitives since race conditions are not a concern with single linear thread execution.

**4. State Isolation:** Threading has a cleaner visualization of state isolation, with each thread having it's own isolated state. As mentioned above this was another reason I chose threading for the project as a way to better visualize the concurrency occuring during the game. By comparison selector state isolation is a bit messier with the isolation done during time slicing.

**5. Scalability:** As mentioned above, selectors may be a better option for a project scaling with many different clients at once, as the overhead required for context switching many individual threads may become too much and bog down the CPU and network. For smaller scale however threading is generally considered the better approach. In summary threading can scale to high levels of concurrency in theory, but in practice it becomes difficult. Selectors are a more consistent and safer choice with high levels of concurrency on a network.

### Part B.2: Library Choices and Rationale
