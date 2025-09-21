# Operating Systems

In my certification in Fundamentals of Programming and Software Engineering at Platzi, we studied **operating systems (OS)**.  

An operating system acts as a key intermediary in your computer or mobile device, translating the instructions from applications (software) into the language that the hardware understands.  

---

## What is an operating system and what is its main function?  
An operating system is the fundamental intermediary between hardware and software. It establishes standards so that programmers do not need to worry about the technical specifications of each physical device.  

Its main role is to allow applications to communicate with physical components in a uniform way, regardless of the variety of hardware.  

**Example**: when an app needs the camera or the keyboard, it doesn’t need to be programmed for each specific hardware model → the operating system translates that interaction.  

---

## How does software communicate with hardware?  
Communication happens through:  

* **Drivers** → programs that allow the operating system to talk to specific hardware.  
* **APIs (Application Programming Interfaces)** → standardized mechanisms that connect applications with the operating system.  

**Example**: Every time an app activates the webcam or plays audio, it is actually using APIs and drivers that make that interaction possible.  

---

## How does an operating system manage computer resources?  
The operating system orchestrates CPU, RAM, and storage among multiple applications running simultaneously:  

* **CPU** → assigns processing cycles between tasks at high speed (multitasking).  
* **RAM** → loads applications into memory; if full, the OS uses the hard drive as virtual memory (swap).  
* **Garbage collection** → frees unused memory.  

If an application consumes too many resources, the system can automatically close it to preserve stability.  

---

## Hierarchy of interrupts and priorities  
Operating systems manage **interrupts** — signals that demand immediate attention from the CPU. Not all interrupts are equal; some have higher priority.  

* Input devices like the **keyboard and mouse** always receive **top priority**.  
* This ensures that, even if the system seems “frozen” because a program is consuming too many resources, the keyboard and mouse continue to respond.  
* The reason: their signals are handled at the highest priority level, guaranteeing user control and preventing total system lock-up.  

---

## Applications that require maximum priority  
Certain processes, such as video games or real-time programs, receive higher access to resources to guarantee speed and immediate response.  

---

## How does the operating system protect access to hardware?  
Operating systems enforce a **ring security architecture**:  

* **Ring 0 (kernel)** → communicates directly with hardware.  
* **Rings 1 and 2** → drivers and APIs.  
* **Ring 3** → user-level applications (browsers, games, office software).  

**Example**: Spotify doesn’t access the speaker directly. It moves from Ring 3 → API → kernel → hardware.  

---

## Other types of operating systems  
* **PCs** → Windows, Linux, macOS  
* **Mobile devices** → Android, iOS  
* **Wearables** → watchOS, GarminOS  
* **Virtual reality** → Horizon OS, VisionOS  
* **Specialized systems** → QNX for cars and medical systems  

---

⚡ **Conclusion**  
Operating systems are much more than simple programs: they are **complete ecosystems** that manage resources, security, and communication between hardware and software, making our entire digital experience possible.  

✍️ John López  

👉 [Visit my GitHub](https://github.com/JohnJacobV8)  
👉 [Connect with me on LinkedIn](https://www.linkedin.com/in/johnjacobv8)  
🌐 English C1 (advanced professional)  

<img width="1024" height="1536" alt="OS" src="https://github.com/user-attachments/assets/a715ff5c-6b78-48b1-9348-28b23b86bcfb" />
