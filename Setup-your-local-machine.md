# How to setup:

You will need to install Node.js & setup a server.

1. Create a **WLAN**:

        netsh wlan set hostednetwork mode=allow ssid=ttt key=1234okok
        netsh wlan start hostednetwork

2. Make sure that any *tester device* is connected to the network above.

3. From the command line, run the `ipconfig` command; write down your localhost server's IP address.

4. In the `gameutils.Constants` class, modify the server's credentials according to your local configuration:

        public class Constants {
            public static final String SERVER_IP = "YOUR_SERVER_IP"; // 192.168.173.1 (default)
            public static final String SERVER_PORT = "SERVER_PORT";  // :3000 (default)
            public static final String SERVER_IP_ADDRESS = String.format("http://%s:%s", SERVER_IP, SERVER_PORT);
        }

5. Finally, make sure to **disable** all the firewalls on your machine.

6. Get the server code from here: [TicSocketToe](https://github.com/akramsaouri/TicSocketToe)

7. Browse to the home directory, & run `node app`.