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
> **1. Resource Overhead:** As mentioned above, this was a main consideration when comparing threading and selectors. While threading requires significantly more overhead in terms of memory, OS resources, and hardware as the concurrency scales, for a Battleship project of this scale with just two clients, managing two threads was appropriate. By comparison for a game session involving many clients selector might be a better choice as a single thread can manage them concurrently via time slicing.

> **2. Context Switching:** With threading context switching occurs with OS level context switches. By comparison a selector uses a single thread and switches context through time slicing. The switching is much more intensive and resource heavy for threading, where with each switching of a thread an entirely new state must be reloaded onto the program stack. By comparison with selectors the context switch through  time slicing occurs entirely within the application space (server.py and client.py) and does not involve low level stack swaps. For many threads this could be a nightmare, but again manageable for just the two client threads needed for Battleship.

> **3. Synchronization Primitives:** Threading requires the use of synchronization primites like mutex locks and thread-safe queues. For this projefct lock tokens were used to ensure only one client thread had access to critical sections of code at one time to avoid race conditions regarding game state. By comparison selectors only have a single thread executing the entire time, doing away with the need for synchronization primitives since race conditions are not a concern with single linear thread execution.

> **4. State Isolation:** Threading has a cleaner visualization of state isolation, with each thread having it's own isolated state. As mentioned above this was another reason I chose threading for the project as a way to better visualize the concurrency occuring during the game. By comparison selector state isolation is a bit messier with the isolation done during time slicing.

> **5. Scalability:** As mentioned above, selectors may be a better option for a project scaling with many different clients at once, as the overhead required for context switching many individual threads may become too much and bog down the CPU and network. For smaller scale however threading is generally considered the better approach. In summary threading can scale to high levels of concurrency in theory, but in practice it becomes difficult. Selectors are a more consistent and safer choice with high levels of concurrency on a network.

### Part B.2: Library Choices and Rationale
| Python Library | Rationale|
| --- | --- |
| socket | Python library for TCP communication between server and clients. Simple high level approach to TCP communication management |
| threading | Python library to implement concurrency threads for each client. Rationale for using threading over selectors is explained in depth in section B.1|
| json | Python library adding JSON support. Used for parsing the newline-delimited JSON messages, which was decided early on to use as a custom protocol for the project to differentiate messages on the wire|
| argparse | Python library for parsing the command line flags -p, -i, -a, and -h when launching client and server programs from command line|
| logging | Python library that allows for a simple logging solution for the server, logging events in real time and labled by thread |
| time | Simple Python library used to add timestaps for logging and protocol messages |
| sys | Python library used for exiting on errors and checking OS version |
| randon | Python library used to randomize ship placement with the AUTO command |

> One of my key goals for AI prompting strategy was to ensure only high level, well known, and well integrated Python libraries were used for the project and that was achieved. It was marked as a priority for AI prompting and ensured that reading and debugging the code is easier compared to letting the AI model use whatever random 3rd party libraries it wants with unfamiliar syntax and documentation.

### Part B.3: Project Retrospective

**What went right:**
```text
My project documents have been comprehensive and detailed since the start of the semester. I found because of this it was fairly easy to prompt the AI model for correct client.py and server.py scripts adhering to the spec that I laid out over the last few months. Only a few detailed prompts were needed for the code generation once all of the project documents were loaded into the model's context window.

My strategy to keep AI code generation simple and streamlined was successful and the model correctly used basic Python networking and system libraries for everything as specified in the AI Prompts write up. This ended up being important in order to have clean and readable code at the end to be able to understand the scope of the codebase.

Having detailed, correct Mermaid diagrams for the project FSMs was also important and contributed to ensuring the AI adhered to state and logic transition requirements for the Battleship game. This might have been the most important core requirement we implemented over the course of the semester. Without the detailed diagrams I could see it being easy for the AI model to skew off course with it's logic and networking protocol decisions.
```

**What could be improved:**
```text
Doing the project again I would likely choose my own custom game to implement intstead of a well known pre-created game like Battleship. This was mentioned in class and I agree with the point that this forces the student to "own" the design more. Still with Battleship I made a point to design the FSM logic myself (even if an AI model was mostly familiar with it) and ensure that I understood the design decisions and generated code base.

One roadblock encountered during the project was that it was a bit difficult getting everything configured on CML correctly for the project. It was a good learning experience but getting everything configured correctly on the router as well as having the external connector connect properly to github and run the code on CML nodes took some debugging and trial and error of ensuring correct dependencies were installed.

In terms of project design I am happy with most of the design decisions which allowed for fairly smooth design of the logic and generation of the codebase. I was able to generate the required code for client.py and server.py with just a few detailed prompts including the design docs loaded into the AI context window, but doing it again in the future I think instead I would try a more "fine grain" approach to the code generation, going line by line, function by function, etc. Even if it takes longer it ensures better understanding of the codebase at the start compared to going back later and reading over everything at a high level which is what I ultimately ended up doing.
```