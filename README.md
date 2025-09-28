

 Steps Performed:

1. Checked Telnet on Localhost

telnet 127.0.0.1 23

Result: Connection refused (Telnet service not running).


2. Installed Netcat (if missing)

sudo apt update
sudo apt install netcat-traditional -y


3. Started a Netcat Listener on Port 23

sudo nc -l -p 23

This opens port 23 and listens for incoming connections.


4. Tested Connection with Telnet
In another terminal:

telnet 127.0.0.1 23

This time the connection was successful.

Anything typed in the telnet window appeared in the Netcat terminal.




 Observations:

By default, port 23 (Telnet) is closed on Kali Linux.

After starting a listener, the port became open and accessible.

This shows how attackers may scan for open ports to find potential vulnerabilities.


 Tools Used:

Kali Linux

Telnet

Netcat (nc)


 Note :

This is only a lab demonstration. Telnet is an insecure protocol and should not be used in production. Always prefer secure alternatives like SSH
