[French version of the page here](Distributed-computing-FR)

# Distributed Computing: The Master and its Workers

Here we'll discuss a part that seems simple on the surface but is a coordination nightmare in the background: **distributed computing**. If rendering a 4K image with 1000 samples per pixel on your laptop makes you wish you were born with quantum computers, this section is for you. The idea is simple: divide and conquer, but on a network scale.

## The Basic Principle: Client-Server

Our architecture relies on a classic yet devilishly efficient model: **client-server**. Imagine a beehive: a queen that coordinates and workers that do the job. Here, it's the same, but with less pollen and more pixels.

### The Server (The Master)

The server is the brain of the operation, the conductor. Its role is noble but minimalist:

1.  **Entry Point**: It runs in a loop on a machine, listening on a network port, patiently waiting for clients to lend a hand.
2.  **Recipe Book**: It knows the scene to render perfectly (the camera, objects, materials, etc.). It is the only entity with this global vision.
3.  **Task Distributor**: When a client connects and asks "What should I do, boss?", the server gives it the map, and the client sends back what it calculates.
4.  **Result Collector**: Finally, and this is its last major role, it receives the **samples** calculated by the clients and diligently adds them to the final image, which improves bit by bit.

### The Client (The Worker)

The client is the muscle of the operation. A calculation beast with no soul-searching (and no graphical interface).

1.  **Calculation Machine**: Its only purpose in life is to eat ray calculations and spit out samples. It knows nothing of the world beyond the task it's given.
2.  **No Interface (Headless)**: No window, no display. This allows launching clients on very lightweight remote machines, even on cloud servers. All their power is dedicated to pure calculation (we ourselves rented GPUs on servers to speed up some renders).
3.  **Ephemeral**: A client connects, does its job, sends its results, and can either receive a new task unless it has been disconnected. The logic is simple and robust.

## Networking in C: Welcome to the Low Level

Here, we leave the cozy world of high-level libraries to dive into the depths of **BSD sockets** and system programming. Hold on tight, we're going to send so much `char *` it'll make you regret it.
It will be hard to convey the hell that is C networking without concrete examples, so we'll chew on a bit of code here :)

### The Socket Dance

All the (black) magic of networking relies on **sockets**. Imagine them as pipes with a person at each end: the server creates one and starts listening, and the clients create another to call.

```c
// --- Server Side (setup) ---
int server_fd = socket(AF_INET, SOCK_STREAM, 0); // Creating the pipe

// ... configure address and port (struct sockaddr_in)...

// The main loop: accept() is the blocking operation, the deep sleep
while (1) {
    int client_socket = accept(server_fd, (struct sockaddr *)&client_addr, &addrlen);
    // At this point, a client has connected its pipe to ours!
    // ... Now we need to handle this connection...
}
```
> The knowledgeable eye might notice that network sockets use... FDs! Indeed, you learn something new every day, and in a computer, everything is an fd: a file, a terminal, and now a network socket. Indeed, for simplicity's sake, our socket puts on a mustache and disguises itself as a simple fd, easier to manage.

The problem? `accept()` blocks. If we stay there, we can only handle one client at a time. This is where our friend **multithreading** comes in.

### One Client, One Thread (The "Accept Loop")

The solution is elegant and classic: as soon as a client connects, we entrust its `client_socket` (its **file descriptor** or `fd`) to a dedicated thread. The main thread can then immediately return to `accept()` to welcome the next client.

This is essential to handle multiple clients, but we consequently end up with threads to manage.

### The Little Authentication Ritual (The "Handshake")

Before entrusting work to a stranger, we verify its identity (in a very basic way, we're calculating small images, not a Disney movie). The protocol is simple but effective:

1.  **Challenge**: Upon connection, the server generates a random string (a **nonce**) and sends it to the client.
2.  **Response**: The client knows a secret password. It combines the password and the nonce, calculates their hash (using **djb2** in our case, we're not pushing it too far) and sends this signature back to the server.
3.  **Verification**: The server does the exact same calculation on its side. If the two hashes match, the client is legitimate. Otherwise, `close(client_fd)`.

The advantage of this system is that neither the client nor the server exposes its password, while sending a unique key upon connection.

**The important point**: This exchange is the very first one that takes place. Once passed, the communication channel is considered reliable and we can move on to serious business: sending tasks and receiving samples.

This system is, however, not infallible at all. A client with a good password can then send anything it wants, and for example, with a modified program, a client could corrupt the final render.

## The Custom Protocol: Sending the Universe Through a Pipe

Once the client is authenticated, it's time to give it the tools to work. Our goal: to send it **the entire scene** (the geometry, materials, BVH accelerator, etc.). We don't let the client touch anything; we avoid problems. To illustrate this, we send our new worker the complete factory plan so they can work on it remotely.

For this complex operation to remain manageable, we developed a small custom protocol, based on sending **packets with a custom header**.

### The Art of the Custom Header

The principle is simple and powerful: every important data shipment is preceded by a small header that says "Heads up, here comes the data!".

Our header fits in 10 bytes:
```c
uint64_t data_size;  // The size of the data following this header
uint16_t data_type;  // An ID indicating the NATURE of the data (an enum value)
```

But be careful, the socket only lets us send `char`s, so how do we do it?? The answer is rather simple: we play with pointers and casts, as only C developers know how. After all, 1 uint64_t, which is 8 bytes, is just 8 `char`s, right?

```c
// --- Server Side ---
char    header[10];

*(uint64_t *)header = size;
*(uint16_t *)(header + 8) = type;
send(sockfd, header, 10, 0);
```

This is where the magic (or horror, depending on your POV) happens. We treat a simple `char` array as a `uint64_t`, then as a `uint16_t`, without worrying about memory alignment. C trusts us, and it's both terrifying and liberating.

The client receives this and does the reverse on its end, and voilà, we have the data.

### The C Philosophy: "Types? Merely a Suggestion."

This approach perfectly illustrates the philosophy of C. The language gives you extremely powerful low-level tools and trusts you to use them wisely. You can interpret the same block of memory (`char[10]`) as two entirely different types (`uint64_t` / `uint16_t`) with a few pointer operations. This is what makes C both dangerous and incredibly effective for this kind of task.

![types meme](https://imgur.com/NdRUZm0.png)

## The Client Sends Back the Goods: Flow Optimization

Once the client is running, it calculates and **accumulates** samples for the server. But we can't let it spam the server with thousands of small packets: it would kill the bandwidth and the server's performance.

Our solution: a batched sending policy with a **minimum timer**. The client waits at least **30 seconds** between sends. This allows:
1.  Grouping a maximum of samples into a single send.
2.  Drastically reducing network overhead caused by TCP headers.
3.  Avoiding overloading the server which has to integrate this data.

### The Client's Response Header

When the timer expires, the client prepares a packet for the server. As for reception, it uses a **custom header** of 14 bytes to describe the following data:

```c
char header[14];

*(uint64_t *)header = data_size;
*(uint16_t *)(header + 8) = accumulated_samples;
*(uint32_t *)(header + 10) = current_animation_frame;
```

**Field meanings:**
- **`data_size`**: The raw size (in bytes) of the sample data block following the header. Crucial for the server to know how many bytes to read.
- **`accumulated_samples`**: The number of samples this packet represents. Allows the server to accumulate them with its own samples without breaking everything.
- **`current_animation_frame`**: A frame identifier. **Essential for animations!** Prevents the server from mixing samples from frame N with those from frame N+1, which would create an unreadable artifact.

This simple yet robust system ensures collaboration between all machines remains efficient and consistent.

## Synchronization: The Machine Ballet

The real challenge of distributed computing isn't making the machines calculate, but making them **work together** coherently, especially on an animation where the scene evolves.

### The Final Countdown (Static Render)

During a fixed image render, each client calculates until it reaches the number of samples requested by the server. But they don't all finish at the same time!

- **The Patient Server**: When a client finishes, it sends its last packet. The server, however, waits an **additional 30 seconds** after the "theoretical end" of the render. This window ensures we receive the **final samples** from all clients, even those with a slow connection or a slightly long final calculation. It's the minimal courtesy to avoid cutting someone off mid-send.

### The Race Against the Clock (Animation)

For an animation, it's a whole different ball game. Each frame is a new render, with a **potentially different scene state**.

- **New Map, New Deal**: For each new frame, the server **resends the updated scene** (the map) to all connected clients, using the same custom header protocol. The clients then discard their old state and start from scratch on the new frame.
- **Staying in Phase**: The `current_animation_frame` field in the client header becomes vital. It allows the server to **silently ignore** sample packets arriving late for a previous frame. A client slow on frame 42 while everyone else has moved to frame 43? Its packets will be discarded. It's cruel, but necessary for the animation render to progress at a steady pace.

## Conclusion

Our distributed computing system, although rudimentary, is incredibly effective. It transforms a network of disparate computers into a single, immense calculating machine, capable of tackling complex renders (thanks to 42's Dell clusters).

---

**Note to OVH**

> *To boost our rendering speeds a bit, we tried to rent 2 H100s from OVH. After a support ticket, the response was a polite refusal, stating that our ray tracer project was "not serious enough" to justify access to such a resource. We'll make do with the 5090s...*