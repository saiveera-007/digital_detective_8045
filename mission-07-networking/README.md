# Mission 7 - ***How computers communicate***

## Task/Objective 

Explain basic network types and concepts, observe network lookup and connectivity information, and describe what happens when a website opens.

## Work Completed 

### Task 7.1 — Network concepts

| **Concept** | **Explanation** | **Example** |
|---|---|---|
| ***LAN*** | A network that connects devices in a small area. | **Devices connected to Wi-Fi at home.** |
| ***MAN*** | A network that covers a city or a large campus area. | **A network connecting offices around one city.** |
| ***WAN*** | A network that connects devices over large distances. | **The internet.** |
| ***DNS*** | A service that finds the IP address associated with a domain name. | **DNS looks up `example.com` when I enter it in a browser.** |
| ***Router*** | A device that connects networks and forwards data between them. | **A home router connects devices to the internet.** |
| ***Protocol*** | A set of rules that devices follow to communicate. | **HTTPS is used for secure website communication.** |
| ***Packet switching*** | Data is split into small packets and reassembled at its destination. | **A photo sent over the internet travels as packets.** |
| ***Client-server*** | A client requests something; a server provides it. | **A browser requests a webpage from a web server.** |

### Task 7.2 — Observe network information

- **Connectivity test:** I ran `ping -c 4 example.com`. All four packets received replies, with 0% packet loss and an average round-trip time of about 17 ms. This checks whether the example domain responds to my computer and estimates the delay.
- **DNS lookup:** I ran `nslookup example.com`. It displayed the domain name and two IP addresses returned for it at the time of my lookup.
- **DNS role:** DNS finds the IP address associated with a website name. This lets a browser use a name such as `example.com` to locate the website’s server.

### Task 7.3 — What happens when I open a website?

1. I enter a website name in my browser. The browser acts as the client.
2. The browser uses DNS to find the IP address associated with that website name.
3. The browser sends a request to that address using a protocol such as HTTPS.
4. My router forwards the request across the network toward the website’s server.
5. The server receives the request and sends a response with the webpage’s data.
6. The browser receives the response and displays the webpage on my screen.

## 4. Commands / tools used

- `ping -c 4 example.com` — checked whether `example.com` responded and measured the reply delay.
- `nslookup example.com` — looked up the IP addresses returned for `example.com`.
- VS Code — used to write and edit this README.

## 5. My understanding

I learned that LAN, MAN, and WAN describe networks of different sizes. DNS finds the IP address associated with a website name. Routers forward data across networks, and a browser acts as a client that requests a webpage from a server.

## 6. Difficulties faced

I needed to distinguish the DNS server address from the addresses returned for `example.com`.

## 7. How I resolved them

I read the DNS lookup results carefully and recorded the website’s returned addresses, leaving the DNS server address out of my public notes.

## 8. Evidence / files

- `mission-07-networking/README.md`

## 9. Commit details

- `7d6be48` — Explain networking concepts and website communication