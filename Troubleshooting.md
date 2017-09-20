## Google's Android Emulator - Error Code 1006

The Android Emulator uses the Quick Emulator (QEMU) hypervisor. By default, the guest OS is not directly accessible from the host or the external network. We have two options to bridge a connection between the development environment and android emulator.

### Windows Prerequisite

If you are running Microsoft Windows, you may need to enable the **Telnet Client** feature before issuing the following commands.

### Setting up redirection through the Emulator Console

First, determine the console port number for the target emulator instance. For example, the console port number for the first emulator instance launched is 5554. Next, connect to the console of the target emulator instance, specifying its console port number, as follows:

`telnet localhost 5554`

Once connected, use the `redir` command to work with redirection. To add a redirection, use:

`add tcp:<host-port>:<guest-port>`

where <host-port> and <guest-port> set the mapping between your own machine and the emulated system, respectively.

For example, the following command sets up a redirection that handles all incoming TCP connections to your host (development) machine on localhost:9098 and will pass them through to the emulated system on 10.0.2.15:9099:

`redir add tcp:9098:9099`

Back at UI Sleuth, click the **Manual Connection** tab. Connect to the address `localhost` and port `9098`.

### Setting up redirection through adb

The Android Debug Bridge (adb) tool provides port forwarding, an alternate way for you to set up network redirection. For more information, see [Forwarding Ports](https://developer.android.com/studio/command-line/adb.html#forwardports) in the adb documentation.

