Welcome to the assignment-10-vpn wiki!

Task 1: Network Setup
We will first set up the network for the gateway, followed by Host V then
Host U. After which, we will test that the network behavior's is in line with
what is suggested for the lab.

For the Gateway, set up a additional network adapter. Before booting up
the VM, navigate to the Network panel by selecting the right machine,
followed by Settings and then Network . Navigate to Adapter 2 , check
the box for “Enable Network Adapter”, and fill in the following fields as
according to the image below:

Gateway Server:
![Screenshot 2023-10-27 230104](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/f3b5d65f-2fa1-488d-a4c1-a7f49c7576da)



Gateway to all the host
![Screenshot 2023-10-27 230220](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/770f054b-d9c0-40ac-a8ac-c5d13ea8bee3)


Checking the ping commands to all the IP
![Screenshot 2023-10-27 230244](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/af16a42b-fb52-47ea-9897-37b52c415957)
 
The devices are not connecting since that are not on the same network.
Task 2: Create and Configure TUN Interface
Task 2.a: Name of the Interface

````
import fcntl
import struct
import os
import time
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack(’16sH’, b’ lin%d’, IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode(’UTF-8’)[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
while True:
time.sleep(10)
````
![Screenshot 2023-10-27 230304](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/773c54c0-c9cf-408f-aeb4-6e0afd055d98)


the above code create a new TUN interface lin0 ip address | grep lin0
![Screenshot 2023-10-27 230316](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/de3f1b7f-9a7e-4a0a-be97-faffd9b4d1ce)

Task 2.b: Set up the TUN Interface
````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))
while True:
 time.sleep(10)
 # Your packet processing logic can go here
````
![Screenshot 2023-10-27 230359](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/200cf908-8d38-431c-8c2d-24d355b69cba)

In the first line, UP, LOWER_UP indicates that the suz0 tunnel interface is enabled,and the device is 
connected to the network.
The last line indicates that the IP address subnet 192.168.53.99/24 was assigned tothe tun interface.
Task 2.c: Read from the TUN Interface
````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)

ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))
while True:
 try:
 # Get a packet from the tun interface
 packet = os.read(tun, 2048)
 
 # Process the packet using Scapy
 ip = IP(packet)
 
 # Add your packet processing logic here
 print(ip.summary())
 
 except Exception as e:
 print(f"Error processing packet: {e}")
 
 time.sleep(1) # Adjust the sleep time as needed
````

![Screenshot 2023-10-27 230421](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/6d755b6e-6e22-4fe0-8073-89661f827c2b)

Please run the revised lin.py program on Host U, configure the TUN interface accordingly, and then 
conduct the following experiments. Please describe your observations:
=> On Host U, ping a host in the 192.168.53.0/24 network. What are printed out by the lin.py 
program? What has happened? Why?
At the same time, tun.py prints IP / ICMP 192.168.53.99 > 192.168.53.20 echo- request 0 / Raw as 
seen below.
Task 2.d: Write to the TUN Interface
After getting a packet from the TUN interface, if this packet is an ICMP echo request packet, 
construct a corresponding echo reply packet and write it to the TUN interface. Please provide 
evidence to show that the code works as expected.
the above process can be done by using this code
````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))
# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
 pkt_in = IP(bytes_in)
 if ICMP in pkt_in and pkt_in[ICMP].type == 8:
 return True
 return False
# Function to create an ICMP echo reply
def create_icmp_reply(bytes_in):
 pkt_in = IP(bytes_in)
 ip_out = IP(src=pkt_in.dst, dst=pkt_in.src)
 pkt_out = ip_out / pkt_in.payload

 pkt_out[ICMP].type = 0
 return bytes(pkt_out)
while True:
 try:
 # Get a packet from the tun interface
 packet = os.read(tun, 2048)
 
 # Check if the packet is an ICMP echo request
 if check_icmp_req(packet):
 # Create an ICMP echo reply packet
 reply_bytes = create_icmp_reply(packet)
 
 # Write the reply to the tun interface
 os.write(tun, reply_bytes)
 else:
 # Process the packet using Scapy
 ip = IP(packet)
 print(ip.summary())
 
 except Exception as e:
 print(f"Error processing packet: {e}")
 
 time.sleep(1) # Adjust the sleep time as needed
````

![Screenshot 2023-10-27 230441](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/2d01bfaf-e760-470f-a892-96e8aaac5a85)

Instead of writing an IP packet to the interface, write some arbitrary data to the interface, and report 
your observation.
````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name

ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))
# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
 pkt_in = IP(bytes_in)
 if ICMP in pkt_in and pkt_in[ICMP].type == 8:
 return True
 return False
while True:
 try:
 # Get a packet from the tun interface
 packet = os.read(tun, 2048)
 
 # Check if the packet is an ICMP echo request
 if check_icmp_req(packet):
 # Write arbitrary data to the tun interface
 os.write(tun, bytes("arbitrary data", encoding="utf-8"))
 else:
 # Process the packet using Scapy
 ip = IP(packet)
 print(ip.summary())
 
 except Exception as e:
 print(f"Error processing packet: {e}")
 

 time.sleep(1) # Adjust the sleep time as needed

````
![Screenshot 2023-10-27 230459](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/41dae7e0-1ac5-4e6f-b46b-d3e7e8884b8b)

When sudo ./task26.py is run, WireShark can be used to capture the packets in lin0 interface. After 
ping 192.168.53.20 is executed in a new terminal, WireShark logs the following packets:

![Screenshot 2023-10-27 230512](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/cced19ba-72e6-4559-aac9-8cea21bc3927)

Based on the above, it can be observed that because arbitrary data instead of IP packets were 
written to the interface, the bytes written to the tunnel were not valid and the request pings do not 
receive responses.
Task 3: Send the IP Packet to VPN Server Through a Tunnel
On Host U, a host in 192.168.53.0/24 , 192.168.53.20 was pinged as seen below.

![Screenshot 2023-10-27 230526](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/cd69238c-984d-4489-a9b1-08a87bbc2118)

As seen, the packets are transmitted but there were no ICMP echo reply packets. At the same time, 
Inside: 192.168.53.99 --> 192.168.53.20 statements are printed on the VPN Server as seen below.

![Screenshot 2023-10-27 230541](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/088c7671-6930-4847-bfc3-2580d43cbaed)

Our ultimate goal is to access the hosts inside the private network 192.168.60.0/24 using the tunnel. 
Let us ping Host V, and see whether the ICMP packet is sent to VPN Server through the tunnel. If not, 
what are the problems?
On Host U, a host in 192.168.60.0/24 , 192.168.60.20 , is pinged as shown below. Note that 
client.py should still be running in a separate terminal.

![Screenshot 2023-10-27 230558](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/0a20df83-29c3-4511-b51a-6342f85f6dd2)


However, the VPN Server does not receive the packets and thus the suz_server.py script does not 
output anything as seen below.

![Screenshot 2023-10-27 230611](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/4cafeb78-57ca-4546-80e2-731cbba7e4bf)

we need to solve this problem, so the ping packet can be sent through the tunnel. This is done 
through routing, i.e., packets going to the 192.168.60.0/24 network should be routed to the TUN 
interface and be given to the suz_client.py program.
In tun_client.py , the following line can be added to route packets meant for 192.168.60.0/24 
through the lin0 tunnel.
os.system("ip route add 192.168.60.0/24 dev {}".format(ifname))
since i incorporated this command in the code itself i omitted this On Host U, after the routing is 
done, 192.168.60.20 is pinged again as shown below

![Screenshot 2023-10-27 230629](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/e8086b25-a17e-479e-8832-7ffff5aa1f8f)


On the VPN Server, we can now see that the ICMP packets are received as shown below.

![Screenshot 2023-10-27 230641](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/6ec52d75-e041-47bd-b670-5c706676e701)


Transferring of ICMP to the internal network
````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
import socket
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000


# Configuration for the VPN Server
SERVER_IP = "10.0.2.4" # Replace with the actual server IP address
SERVER_PORT = 9090 # Replace with the actual server port number
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))
# Create a UDP socket for sending data
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
 pkt_in = IP(bytes_in)
 if ICMP in pkt_in and pkt_in[ICMP].type == 8:
 return True
 return False
# Function to create an ICMP echo reply
def create_icmp_reply(bytes_in):
 pkt_in = IP(bytes_in)
 ip_out = IP(src=pkt_in.dst, dst=pkt_in.src)


 pkt_out = ip_out / pkt_in.payload
 pkt_out[ICMP].type = 0
 return bytes(pkt_out)
try:
 while True:
 # Get a packet from the tun interface
 packet = os.read(tun, 2048)
 
 # Check if the packet is an ICMP echo request
 if check_icmp_req(packet):
 # Create an ICMP echo reply packet
 reply_bytes = create_icmp_reply(packet)
 
 # Write the reply to the tun interface
 os.write(tun, reply_bytes)
 else:
 # Send the packet via the tunnel using UDP
 sock.sendto(packet, (SERVER_IP, SERVER_PORT))
 
 time.sleep(1) # Adjust the sleep time as needed
except Exception as e:
 print(f"Error processing packet: {e}")
finally:
 # Close the resources when done
 os.close(tun)
 sock.close()
````

after this we will use the other client.py code to send ICMP packet to the internal network 
192.168.60.1
````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
import socket
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))
# Add a route for the 192.168.60.0/24 network through the tun interface
os.system("ip route add 192.168.60.0/24 dev {}".format(ifname))

# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
 pkt_in = IP(bytes_in)
 if ICMP in pkt_in and pkt_in[ICMP].type == 8:
 return True
 return False
# Define the server's IP address and port
SERVER_IP = "10.0.2.4" # Replace with the actual server IP address
SERVER_PORT = 9090 # Replace with the actual server port number
# Create a UDP socket
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
while True:
 try:
 # Get a packet from the tun interface
 packet = os.read(tun, 2048)
 
 # Check if the packet is an ICMP echo request
 if check_icmp_req(packet):
 # Write arbitrary data to the tun interface
 os.write(tun, bytes("arbitrary data", encoding="utf-8"))
 else:
 # Process the packet using Scapy
 ip = IP(packet)
 print(ip.summary())
 
 # Send the packet via the tunnel
 sock.sendto(packet, (SERVER_IP, SERVER_PORT))

 except Exception as e:
 print(f"Error processing packet: {e}")
 
 time.sleep(1) # Adjust the sleep time as needed
````
server program
server program for task 3
````
#!/usr/bin/python3
import socket
from scapy.all import *
IP_A = "0.0.0.0"
PORT = 9090
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((IP_A, PORT))
while True:
 data, (ip, port) = sock.recvfrom(2048)
 print("{}:{} --> {}:{}".format(ip, port, IP_A, PORT))
 pkt = IP(data)
 print("Inside: {} --> {}".format(pkt.src, pkt.dst))
````
Task 4: Set Up the VPN Server

After tun server.py gets a packet from the tunnel, it needs to feed the packet to the kernel, so the 
kernel can route the packet towards its final destination. This needs to be done through a TUN 
interface, just like what we did in Task 2. Please modify tun server.py, so it can do the following: • 
Create a TUN interface and configure it. • Get the data from the socket interface; treat the received 
data as an IP packet. • Write the packet to the TUN interface. Before running the modified tun 
server.py, we need to enable the IP forwarding. Unless specifi-cally configured, a computer will only 

act as a host, not as a gateway. VPN Server needs to forward packetsbetween the private network 
and the tunnel, so it needs to function as a gateway. We need to enable the IP forwarding for a 
computer to behave like a gateway. IP forwarding can be enabled using the following command:
$ sudo sysctl net.ipv4.ip_forward=1
since i have already incorporated this command in the program itself we can skip this command
now Testing. If everything is set up properly, we can ping Host V from Host U. The ICMP echo 
requestpackets should eventually arrive at Host V through the tunnel. Please show your proof. It 
should be noted that although Host V will respond to the ICMP packets, the reply will not get back to 
Host U, because we have not set up everything yet. Therefore, for this task, it is sufficient to show 
(using Wireshark) that the ICMP packets have arrived at Host V.
client
````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
import socket
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)


# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))
# Add a route for the 192.168.60.0/24 network through the tun interface
os.system("ip route add 192.168.60.0/24 dev {}".format(ifname))
# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
 pkt_in = IP(bytes_in)
 if ICMP in pkt_in and pkt_in[ICMP].type == 8:
 return True
 return False
# Define the server's IP address and port
SERVER_IP = "10.0.2.4" # Replace with the actual server IP address
SERVER_PORT = 9090 # Replace with the actual server port number
# Create a UDP socket
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
while True:
 try:
 # Get a packet from the tun interface
 packet = os.read(tun, 2048)
 

 # Check if the packet is an ICMP echo request
 if check_icmp_req(packet):
 # Write arbitrary data to the tun interface
 os.write(tun, bytes("arbitrary data", encoding="utf-8"))
 else:
 # Process the packet using Scapy
 ip = IP(packet)
 print(ip.summary())
 
 # Send the packet via the tunnel
 sock.sendto(packet, (SERVER_IP, SERVER_PORT))
 except Exception as e:
 print(f"Error processing packet: {e}")
 
 time.sleep(1) # Adjust the sleep time as needed
````
server
````
#!/usr/bin/python3
import fcntl
import struct
import os
import socket
import subprocess
from scapy.all import *
# Enable IP forwarding
subprocess.run(["sudo", "sysctl", "net.ipv4.ip_forward=1"])
TUNSETIFF = 0x400454ca


IFF_TUN = 0x0001
IFF_NO_PI = 0x1000
TUN_IP = "192.168.53.98" # IP address of the TUN interface on the server
SERVER_IP = "10.0.2.4" # VPN Server's IP on NAT Network
PORT = 9090
# Create the TUN interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'lin%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Set up the TUN interface with an IP address
os.system("ip addr add {}/24 dev {}".format(TUN_IP, ifname))
# Enable the TUN interface
os.system("ip link set dev {} up".format(ifname))
# Create a UDP socket to receive data from the VPN Client
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((SERVER_IP, PORT))
while True:
 try:
 data, (ip, port) = sock.recvfrom(2048)
 print("{}:{} --> {}:{}".format(ip, port, SERVER_IP, PORT))
 pkt = IP(data)
 print("Inside: {} --> {}".format(pkt.src, pkt.dst))


 # Write the packet to the TUN interface
 os.write(tun, bytes(pkt))
 except Exception as e:
 print(f"Error processing packet: {e}")
````
wireshark output
As seen, Host V receives the echo request packets from the Host U / VPN Client, meaning that the 
task was performed successfully.
Task 5: Handling Traffic in Both Directions
On Host V, the default gateway has to be set as the Gateway with the following command:
server code 
````
#!/usr/bin/python3
import fcntl
import struct
import os
import socket

import subprocess
import select
from scapy.all import *
# Enable IP forwarding
subprocess.run(["sudo", "sysctl", "net.ipv4.ip_forward=1"])
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_NO_PI = 0x1000
TUN_IP = "192.168.53.98" # IP address of the TUN interface on the server
SERVER_IP = "10.0.2.4" # VPN Server's IP on NAT Network
PORT = 9090
# Create the TUN interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'lin%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Set up the TUN interface with an IP address
os.system("ip addr add {}/24 dev {}".format(TUN_IP, ifname))
# Enable the TUN interface
os.system("ip link set dev {} up".format(ifname))
# Create a UDP socket to receive data from the VPN Client
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

sock.bind((SERVER_IP, PORT))
ip = "10.0.2.15" # NAT Network IP for VPN Client
while True:
 # This will block until at least one interface is ready
 ready, _, _ = select.select([sock, tun], [], [])
 for fd in ready:
 if fd is sock:
 data, (ip, port) = sock.recvfrom(2048)
 pkt = IP(data)
 print("From socket <==: {} --> {}".format(pkt.src, pkt.dst))
 os.write(tun, data)
 if fd is tun:
 packet = os.read(tun, 2048)
 pkt = IP(packet)
 print("From tun ==>: {} --> {}".format(pkt.src, pkt.dst))
 sock.sendto(packet, (ip, port))
````
client code
````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
import socket
import select
from scapy.all import *
TUNSETIFF = 0x400454ca

IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))
# Add a route for the 192.168.60.0/24 network through the tun interface
os.system("ip route add 192.168.60.0/24 dev {}".format(ifname))
# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
 pkt_in = IP(bytes_in)
 if ICMP in pkt_in and pkt_in[ICMP].type == 8:
 return True
 return False
# Define the server's IP address and port
SERVER_IP = "10.0.2.4" # Replace with the actual server IP address
SERVER_PORT = 9090 # Replace with the actual server port number

# Create a UDP socket
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
while True:
 try:
 # This will block until at least one interface is ready
 ready, _, _ = select.select([sock, tun], [], [])
 for fd in ready:
 if fd is sock:
 data, (ip, port) = sock.recvfrom(2048)
 pkt = IP(data)
 print("From socket <==: {} --> {}".format(pkt.src, pkt.dst))
 os.write(tun, bytes(pkt))
 if fd is tun:
 packet = os.read(tun, 2048)
 pkt = IP(packet)
 print("From tun ==>: {} --> {}".format(pkt.src, pkt.dst))
 sock.sendto(packet, (SERVER_IP, SERVER_PORT))
 
 except Exception as e:
 print(f"Error processing packet: {e}")
 time.sleep(1) # Adjust the sleep time as needed
````
Executing the server command in the gateway and do the same for the host U
on host U
after that open a telnet connection on host U by typing the command telnet 192.168.60.101

(note: in this scenario we are going to access host_V shell on host_U using telnet the ip address 
192.168.60.101 is the internal gateway address of Host_V)
from the above we can access the host_v shell
wireshark was captured on all the the devices host_u, gateway, host_v to check the packet flow on 
from host_u to host_v and return traffic from host_v to host_u via the gateway
packet captured on host_u

![Screenshot 2023-10-27 230715](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/fead05da-f2ae-4d9b-bfb5-9dcbc93163c4)

packet captured on gateway

![Screenshot 2023-10-27 230726](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/fa026fc6-9d15-4b34-99ef-95770bad999a)

packet captured on host_v

![Screenshot 2023-10-27 230737](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/7cd5f9cb-c1e1-4d10-b8aa-5899a18057d9)


the communication is flawless and all the packets are flowing correctly as per the observations
![Screenshot 2023-10-27 230749](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/ea302287-dea9-43d2-8b91-c81cd7158b2e)

![Screenshot 2023-10-27 230803](https://github.com/kishore0804/assignment-10-vpn/assets/109405629/eefffa53-d08c-4da5-8121-a1a08293d5dd)



