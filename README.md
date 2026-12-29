# Computer Networks Lab Programs

Nine numbered experiments from the supplied college lab study material. These are copyable study references, not a claim of independent authorship. Open a source file and use GitHub’s copy or Raw option, or copy a code block below.

## Program index

| No. | Experiment | Starting command(s) | Source files |
| --- | --- | --- | --- |
| 1 | Point-to-point network and packet drops | `gedit lab1.tcl` / `gedit program1.awk` | [lab1.tcl](01-point-to-point/lab1.tcl) · [program1.awk](01-point-to-point/program1.awk) |
| 2 | Ping messages and congestion | `gedit prg2.tcl` | [prg2.tcl](02-ping-congestion/prg2.tcl) |
| 3 | Ethernet LAN and congestion window | `gedit prog3.tcl` | [prog3.tcl](03-ethernet-lan/prog3.tcl) |
| 4 | CRC-CCITT (16-bit) | `nano CRC4.java` | [CRC4.java](04-crc/CRC4.java) |
| 5 | Bellman–Ford shortest path | `nano ford.java` | [ford.java](05-bellman-ford/ford.java) |
| 6 | TCP client/server file transfer | `nano TCPS.java` / `nano TCPC.java` | [TCPS.java](06-tcp-file-transfer/TCPS.java) · [TCPC.java](06-tcp-file-transfer/TCPC.java) · [sample.txt](06-tcp-file-transfer/sample.txt) |
| 7 | UDP client/server (uppercase echo) | `nano UDPServer.java` / `nano UDPClient.java` | [UDPServer.java](07-udp-client-server/UDPServer.java) · [UDPClient.java](07-udp-client-server/UDPClient.java) |
| 8 | RSA encryption and decryption | `nano RSA.java` | [RSA.java](08-rsa/RSA.java) |
| 9 | Leaky bucket congestion control | `nano lab7.java` | [lab7.java](09-leaky-bucket/lab7.java) |

## Requirements

- Experiments 1–3: NS-2, AWK, and optional NAM/xgraph (Linux lab environment).
- Experiments 4–9: Java JDK. Run commands from the corresponding experiment folder.
- The socket examples bind to loopback only. Use disposable sample files, not personal data. RSA is a textbook demonstration, not production cryptography.

## How to open, type, save and run the programs

1. Open a Linux lab terminal (Ctrl+Alt+T on Ubuntu).
2. Type the file creation command shown before each code block and press Enter.
3. Copy only the program code (not the terminal commands) from GitHub into the editor.
4. In Nano, press **Ctrl+O** (letter O, not zero) to write out; press **Enter** to confirm the filename; then press **Ctrl+X** to exit.
5. Run the commands listed after each program. If you use Gedit, press Ctrl+S to save and close the editor before running.

Use the same terminal folder for each program's files. For client/server programs, open two terminals in that folder.

## Copyable programs

### Program 1: Point-to-point network and packet drops

**[lab1.tcl](01-point-to-point/lab1.tcl)**

**Commands (type this first in the terminal):**

```bash
gedit lab1.tcl
```

If Gedit is unavailable, use `nano lab1.tcl` instead.

**Step 2: Copy and paste this code.**

```tcl
set ns [new Simulator]
set nf [open lab1.nam w]
$ns namtrace-all $nf
set nd [open lab1.tr w]
$ns trace-all $nd
proc finish {} {
global ns nf nd
$ns flush-trace
close $nf
close $nd
catch {exec nam lab1.nam &}
exit 0
}
set n0 [$ns node]
set n1 [$ns node]
set n2 [$ns node]
$ns duplex-link $n0 $n1 1Mb 10ms DropTail
$ns duplex-link $n1 $n2 512kb 10ms DropTail
$ns queue-limit $n1 $n2 10
set udp0 [new Agent/UDP]
$ns attach-agent $n0 $udp0
set cbr0 [new Application/Traffic/CBR]
$cbr0 set packetSize_ 500

$cbr0 set interval_ 0.005
$cbr0 attach-agent $udp0
set sink [new Agent/Null]
$ns attach-agent $n2 $sink
$ns connect $udp0 $sink
$ns at 0.2 "$cbr0 start"
$ns at 4.5 "$cbr0 stop"
$ns at 5.0 "finish"
$ns run
```

**Step 3: Save and exit.**

- In Gedit, press **Ctrl+S**, then close the editor.
- If using Nano instead:
  - Press **Ctrl+O** to write out.
  - Press **Enter** to confirm the filename.
  - Press **Ctrl+X** to exit Nano.



**[program1.awk](01-point-to-point/program1.awk)**

**Commands (type this first in the terminal):**

```bash
gedit program1.awk
```

If Gedit is unavailable, use `nano program1.awk` instead.

**Step 2: Copy and paste this code.**

```awk
BEGIN {
dcount=0;
rcount=0;
}
{
event=$1;
if(event=="d")
{
dcount++;
}
if(event=="r")
{
rcount++;
}
}
END {
printf("The no. of packets dropped: %d\n",dcount);
printf("The no. of packets received: %d\n",rcount);
}
```

**Step 3: Save and exit.**

- In Gedit, press **Ctrl+S**, then close the editor.
- If using Nano instead:
  - Press **Ctrl+O** to write out.
  - Press **Enter** to confirm the filename.
  - Press **Ctrl+X** to exit Nano.

**Run the program:**

```bash
ns lab1.tcl
awk -f program1.awk lab1.tr
```


### Program 2: Ping messages and congestion

**[prg2.tcl](02-ping-congestion/prg2.tcl)**

**Commands (type this first in the terminal):**

```bash
gedit prg2.tcl
```

If Gedit is unavailable, use `nano prg2.tcl` instead.

**Step 2: Copy and paste this code.**

```tcl
#Create Simulator
set ns [new Simulator]


#Use colors to differentiate the traffic
$ns color 1 Blue
$ns color 2 Red


#Open trace and NAM trace file
set ntrace [open prg2.tr w]
$ns trace-all $ntrace
set namfile [open prg2.nam w]
$ns namtrace-all $namfile


#Finish Procedure
proc Finish {} {
global ns ntrace namfile
#Dump all trace data and close the file
$ns flush-trace
close $ntrace
close $namfile


#Execute the nam animation file
catch {exec nam prg2.nam &}

#Find the number of ping packets dropped
puts "The number of ping packets dropped are "
set drops 0
set trace [open prg2.tr r]
while {[gets $trace line] >= 0} {
    if {[lindex $line 0] eq "d" && [lindex $line 4] eq "ping"} { incr drops }
}
close $trace
puts $drops
exit 0
}


#Create six nodes
for {set i 0} {$i < 6} {incr i} {
set n($i) [$ns node]
}


#Connect the nodes
for {set j 0} {$j < 5} {incr j} {
$ns duplex-link $n($j) $n([expr {$j + 1}]) 0.1Mb 10ms DropTail
}


#Define the recv function for the class 'Agent/Ping'
Agent/Ping instproc recv {from rtt} {
$self instvar node_
puts "node [$node_ id] received ping answer from $from with round trip time $rtt ns"
}


#Create two ping agents and attach them to n(0) and n(5)
set p0 [new Agent/Ping]
$p0 set class_ 1
$ns attach-agent $n(0) $p0

set p1 [new Agent/Ping]
$p1 set class_ 1
$ns attach-agent $n(5) $p1
$ns connect $p0 $p1


#Set queue size and monitor the queue
#Queue size is set to 2 to observe the drop in ping packets
$ns queue-limit $n(2) $n(3) 2
$ns duplex-link-op $n(2) $n(3) queuePos 0.5


#Create Congestion
#Generate a Huge CBR traffic between n(2) and n(4)
set tcp0 [new Agent/TCP]
$tcp0 set class_ 2
$ns attach-agent $n(2) $tcp0
set sink0 [new Agent/TCPSink]
$ns attach-agent $n(4) $sink0
$ns connect $tcp0 $sink0


#Apply CBR traffic over TCP
set cbr0 [new Application/Traffic/CBR]
$cbr0 set packetSize_ 500
$cbr0 set rate_ 1Mb
$cbr0 attach-agent $tcp0


#Schedule events
$ns at 0.2 "$p0 send"

$ns at 0.4 "$p1 send"
$ns at 0.4 "$cbr0 start"
$ns at 0.8 "$p0 send"
$ns at 1.0 "$p1 send"
$ns at 1.2 "$cbr0 stop"
$ns at 1.4 "$p0 send"
$ns at 1.6 "$p1 send"
$ns at 1.8 "Finish"


$ns run
```

**Step 3: Save and exit.**

- In Gedit, press **Ctrl+S**, then close the editor.
- If using Nano instead:
  - Press **Ctrl+O** to write out.
  - Press **Enter** to confirm the filename.
  - Press **Ctrl+X** to exit Nano.

**Run the program:**

```bash
ns prg2.tcl
```


### Program 3: Ethernet LAN and congestion window

**[prog3.tcl](03-ethernet-lan/prog3.tcl)**

**Commands (type this first in the terminal):**

```bash
gedit prog3.tcl
```

If Gedit is unavailable, use `nano prog3.tcl` instead.

**Step 2: Copy and paste this code.**

```tcl
# Create Simulator
set ns [new Simulator]

# Use colors to differentiate the traffic
$ns color 1 Blue
$ns color 2 Red

# Open trace and NAM trace file
set ntrace [open prog3.tr w]
$ns trace-all $ntrace
set namfile [open prog3.nam w]
$ns namtrace-all $namfile

# Create flat files to create congestion graph windows
set winFile0 [open WinFile0 w]
set winFile1 [open WinFile1 w]

# Finish Procedure
proc Finish {} {
  # Dump all trace data and close the files
  global ns ntrace namfile winFile0 winFile1
  $ns flush-trace
  close $ntrace
  close $namfile
  close $winFile0
  close $winFile1

    # Execute the NAM animation file
    catch {exec nam prog3.nam &}

    # Plot the Congestion Window graph using xgraph
    catch {exec xgraph WinFile0 WinFile1 &}
    exit 0
}

# Plot Window Procedure
proc PlotWindow {tcpSource file} {
  global ns

    set time 0.1
    set now [$ns now]

    set cwnd [$tcpSource set cwnd_]
    puts $file "$now $cwnd"

    $ns at [expr $now+$time] "PlotWindow $tcpSource $file"
}

# Create 6 nodes
for {set i 0} {$i < 6} {incr i} {
   set n($i) [$ns node]
}

# Create duplex links between the nodes
$ns duplex-link $n(0) $n(2) 2Mb 10ms DropTail
$ns duplex-link $n(1) $n(2) 2Mb 10ms DropTail
$ns duplex-link $n(2) $n(3) 0.6Mb 100ms DropTail

# Nodes n(3), n(4), and n(5) are considered in a LAN
set lan [$ns newLan "$n(3) $n(4) $n(5)" 0.5Mb 40ms LL Queue/DropTail MAC/802_3 Channel]

# Orientation to the nodes
$ns duplex-link-op $n(0) $n(2) orient right-down
$ns duplex-link-op $n(1) $n(2) orient right-up
$ns duplex-link-op $n(2) $n(3) orient right

# Setup queue between n(2) and n(3) and monitor the queue
$ns queue-limit $n(2) $n(3) 20
$ns duplex-link-op $n(2) $n(3) queuePos 0.5

# Set error model on link n(2) to n(3)
set loss_module [new ErrorModel]
$loss_module ranvar [new RandomVariable/Uniform]
$loss_module drop-target [new Agent/Null]
$ns lossmodel $loss_module $n(2) $n(3)

# Set up the TCP connection between n(0) and n(4)
set tcp0 [new Agent/TCP/Newreno]
$tcp0 set fid_ 1

$tcp0 set window_ 8000
$tcp0 set packetSize_ 552
$ns attach-agent $n(0) $tcp0
set sink0 [new Agent/TCPSink/DelAck]
$ns attach-agent $n(4) $sink0
$ns connect $tcp0 $sink0

# Apply FTP Application over TCP
set ftp0 [new Application/FTP]
$ftp0 attach-agent $tcp0
$ftp0 set type_ FTP

# Set up another TCP connection between n(5) and n(1)
set tcp1 [new Agent/TCP/Newreno]
$tcp1 set fid_ 2
$tcp1 set window_ 8000
$tcp1 set packetSize_ 552
$ns attach-agent $n(5) $tcp1
set sink1 [new Agent/TCPSink/DelAck]
$ns attach-agent $n(1) $sink1
$ns connect $tcp1 $sink1

# Apply FTP application over TCP
set ftp1 [new Application/FTP]
$ftp1 attach-agent $tcp1
$ftp1 set type_ FTP

# Schedule Events
$ns at 0.1 "$ftp0 start"
$ns at 0.1 "PlotWindow $tcp0 $winFile0"
$ns at 0.5 "$ftp1 start"
$ns at 0.5 "PlotWindow $tcp1 $winFile1"
$ns at 25.0 "$ftp0 stop"
$ns at 25.1 "$ftp1 stop"
$ns at 25.2 "Finish"

# Run the simulation
$ns run
```

**Step 3: Save and exit.**

- In Gedit, press **Ctrl+S**, then close the editor.
- If using Nano instead:
  - Press **Ctrl+O** to write out.
  - Press **Enter** to confirm the filename.
  - Press **Ctrl+X** to exit Nano.

**Run the program:**

```bash
ns prog3.tcl
```
NAM and xgraph display the simulation and congestion window when installed.


### Program 4: CRC-CCITT (16-bit)

**[CRC4.java](04-crc/CRC4.java)**

**Commands (type this first in the terminal):**

```bash
nano CRC4.java
```

**Step 2: Copy and paste this code.**

```java
import java.util.Scanner;
      import java.io.*;
      public class CRC4 {

         public static void main(String args[]) {

         Scanner sc = new Scanner(System.in);

          //Input Data Stream
          System.out.print("Enter message bits: ");
          String message = sc.nextLine();
          System.out.print("Enter generator: ");
          String generator = sc.nextLine();
       int data[] = new int[message.length() + generator.length() - 1];
       int divisor[] = new int[generator.length()];
       for(int i=0;i<message.length();i++)
                data[i] = Integer.parseInt(message.charAt(i)+"");
       for(int i=0;i<generator.length();i++)
                divisor[i] = Integer.parseInt(generator.charAt(i)+"");

       //Calculation of CRC
       for(int i=0;i<message.length();i++)
       {
                if(data[i]==1)
                        for(int j=0;j<divisor.length;j++)
                                 data[i+j] ^= divisor[j];
       }

       //Display CRC
       System.out.print("The checksum code is: ");
       for(int i=0;i<message.length();i++)
                data[i] = Integer.parseInt(message.charAt(i)+"");
       for(int i=0;i<data.length;i++)
          System.out.print(data[i]);
       System.out.println();

       //Check for input CRC code

System.out.print("Enter checksum code: ");
         message = sc.nextLine();
System.out.print("Enter generator: ");
         generator = sc.nextLine();
data = new int[message.length() + generator.length() - 1];
divisor = new int[generator.length()];
for(int i=0;i<message.length();i++)
         data[i] = Integer.parseInt(message.charAt(i)+"");
for(int i=0;i<generator.length();i++)
         divisor[i] = Integer.parseInt(generator.charAt(i)+"");

//Calculation of remainder
for(int i=0;i<message.length();i++) {
         if(data[i]==1)
                 for(int j=0;j<divisor.length;j++)
                          data[i+j] ^= divisor[j];
}

//Display validity of data
boolean valid = true;
for(int i=0;i<data.length;i++)
         if(data[i]==1){
                 valid = false;
                 break;
}

if(valid==true)
        System.out.println("Data stream is valid");
else
        System.out.println("Data stream is invalid. CRC error occurred.");
}

}
```

**Step 3: Save and exit (Nano).**

- Press **Ctrl+O** to write out.
- Press **Enter** to confirm the filename.
- Press **Ctrl+X** to exit Nano.

**Run the program:**

```bash
javac CRC4.java
java CRC4
```
For the CRC-CCITT polynomial, enter `10001000000100001` as the generator.


### Program 5: Bellman–Ford shortest path

**[ford.java](05-bellman-ford/ford.java)**

**Commands (type this first in the terminal):**

```bash
nano ford.java
```

**Step 2: Copy and paste this code.**

```java
import java.util.Scanner;
        public class ford
        {
          private int D[];
          private int num_ver;
          public static final int MAX_VALUE = 999;
           public ford(int num_ver)
           {
             this.num_ver = num_ver;
             D = new int[num_ver + 1];
           }

        public void BellmanFordEvaluation(int source, int A[][])
        {
         for (int node = 1; node <= num_ver; node++)
          {
             D[node] = MAX_VALUE;
          }

        D[source] = 0;

        for (int node = 1; node <= num_ver - 1; node++)
          {
            for (int sn = 1; sn <= num_ver; sn++)
            {
              for (int dn = 1; dn <= num_ver; dn++)
                {
                  if (D[sn] != MAX_VALUE && A[sn][dn] != MAX_VALUE)
                  {
                          if (D[dn] > D[sn]+ A[sn][dn])
                                  D[dn] = D[sn] + A[sn][dn];
                  }
                }
              }
          }

   for (int sn = 1; sn <= num_ver; sn++)
   {
     for (int dn = 1; dn <= num_ver; dn++)
      {
      if (D[sn] != MAX_VALUE && A[sn][dn] != MAX_VALUE)
      {
           if (D[dn] > D[sn]+ A[sn][dn])
System.out.println("The Graph contains negative egde cycle");               }
  }
}

  for (int vertex = 1; vertex <= num_ver; vertex++)
  {
System.out.println("distance of source"+source+"to"+vertex+"is" + D[vertex]);
   }
}

 public static void main(String[ ] args)
 {
   int num_ver = 0;
   int source;
   Scanner scanner = new Scanner(System.in);
   System.out.println("Enter the number of vertices");
    num_ver = scanner.nextInt();

    int A[][] = new int[num_ver + 1][num_ver + 1];
   System.out.println("Enter the adjacency matrix");
  for (int sn = 1; sn <= num_ver; sn++)
  {
   for (int dn = 1; dn <= num_ver; dn++)
  {
         A[sn][dn] = scanner.nextInt();
         if (sn == dn)
         {
         A[sn][dn] = 0;
         continue;
     }
         if (A[sn][dn] == 0)
         {
         A[sn][dn] = MAX_VALUE;

                }
               }
         }


                System.out.println("Enter the source vertex");
              source = scanner.nextInt();
             ford b = new ford (num_ver);
             b.BellmanFordEvaluation(source, A);
             scanner.close();
         }
}
```

**Step 3: Save and exit (Nano).**

- Press **Ctrl+O** to write out.
- Press **Enter** to confirm the filename.
- Press **Ctrl+X** to exit Nano.

**Run the program:**

```bash
javac ford.java
java ford
```
Enter the vertex count, adjacency matrix and source vertex.


### Program 6: TCP client/server file transfer

**[TCPS.java](06-tcp-file-transfer/TCPS.java)**

**Commands (type this first in the terminal):**

```bash
nano TCPS.java
```

**Step 2: Copy and paste this code.**

```java
import java.net.*;
      import java.io.*;
      public class TCPS
      {
      public static void main(String[] args) throws Exception
      {
      ServerSocket sersock=new ServerSocket(4000, 1, InetAddress.getByName("127.0.0.1"));
      System.out.println("Server ready for connection");

     Socket sock=sersock.accept();

     System.out.println("Connection Is successful and waiting for chatting");

     InputStream istream=sock.getInputStream();

     BufferedReader fileRead=new BufferedReader(new InputStreamReader(istream));

     String fname=fileRead.readLine();

     BufferedReader ContentRead=new BufferedReader(new FileReader(fname));

     OutputStream ostream=sock.getOutputStream();

     PrintWriter pwrite=new PrintWriter(ostream,true);

     String str;

     while((str=ContentRead.readLine())!=null){

     pwrite.println(str);

     }
     sock.close();
     sersock.close();

pwrite.close();
fileRead.close();
ContentRead.close();
}
}
```

**Step 3: Save and exit (Nano).**

- Press **Ctrl+O** to write out.
- Press **Enter** to confirm the filename.
- Press **Ctrl+X** to exit Nano.



**[TCPC.java](06-tcp-file-transfer/TCPC.java)**

**Commands (type this first in the terminal):**

```bash
nano TCPC.java
```

**Step 2: Copy and paste this code.**

```java
import java.net.*;
import java.io.*;
public class TCPC
{
public static void main(String[] args) throws Exception
{
Socket sock=new Socket("127.0.0.1",4000);

System.out.println("Enter the filename");

BufferedReader keyRead=new BufferedReader(new InputStreamReader(System.in));

String fname=keyRead.readLine();

OutputStream ostream=sock.getOutputStream();

PrintWriter pwrite=new PrintWriter(ostream,true);

pwrite.println(fname);

InputStream istream=sock.getInputStream();

BufferedReader socketRead=new BufferedReader(new InputStreamReader(istream));

String str;
while((str=socketRead.readLine())!=null)
{
System.out.println(str);

        }

        pwrite.close();
        socketRead.close();
        keyRead.close();
        }
}
```

**Step 3: Save and exit (Nano).**

- Press **Ctrl+O** to write out.
- Press **Enter** to confirm the filename.
- Press **Ctrl+X** to exit Nano.

**Run the program:**

Create a sample file first: `nano sample.txt`, type `Computer Networks Lab`, then save with Ctrl+O, Enter, Ctrl+X.

Compile both files:
```bash
javac TCPS.java
javac TCPC.java
```
Terminal 1:
```bash
java TCPS
```
Terminal 2 (same folder):
```bash
java TCPC
```
When asked for the filename, enter `sample.txt`.


### Program 7: UDP client/server (uppercase echo)

**[UDPServer.java](07-udp-client-server/UDPServer.java)**

**Commands (type this first in the terminal):**

```bash
nano UDPServer.java
```

**Step 2: Copy and paste this code.**

```java
import java.net.*;
      import java.net.InetAddress;
      class UDPServer
      {
      public static void main(String args[])throws Exception
      {
      DatagramSocket serverSocket = new DatagramSocket(9876, InetAddress.getByName("127.0.0.1"));
      byte[] receiveData=new byte[1024];
      byte[] sendData=new byte[1024];
      while(true)
      {
      System.out.println("Server is Up");

      DatagramPacket receivePacket=new DatagramPacket(receiveData, receiveData.length);
      serverSocket.receive(receivePacket);

      String sentence=new String(receivePacket.getData(), 0, receivePacket.getLength());
      System.out.println("RECEIVED: " + sentence.trim()); // trim to remove padding spaces

      InetAddress IPAddress=receivePacket.getAddress();
      int port=receivePacket.getPort();

      String capitalizedSentence=sentence.toUpperCase();
      sendData=capitalizedSentence.getBytes();

      DatagramPacket sendPacket=new DatagramPacket(sendData, sendData.length,
      IPAddress, port);
      serverSocket.send(sendPacket);
      }
      }
      }
```

**Step 3: Save and exit (Nano).**

- Press **Ctrl+O** to write out.
- Press **Enter** to confirm the filename.
- Press **Ctrl+X** to exit Nano.



**[UDPClient.java](07-udp-client-server/UDPClient.java)**

**Commands (type this first in the terminal):**

```bash
nano UDPClient.java
```

**Step 2: Copy and paste this code.**

```java
import java.io.*;
       import java.net.*;
       import java.net.InetAddress;
       class UDPClient
       {
       public static void main(String[] args)throws Exception
       {
       BufferedReader inFromUser=new BufferedReader(new InputStreamReader(System.in));

       DatagramSocket clientSocket=new DatagramSocket();
       InetAddress IPAddress=InetAddress.getByName("127.0.0.1");

       byte[] sendData=new byte[1024];
       byte[] receiveData=new byte[1024];

       System.out.println("Enter the string to be converted into uppercase: ");
       String sentence=inFromUser.readLine();

       sendData=sentence.getBytes();

       DatagramPacket sendPacket=new DatagramPacket(sendData, sendData.length,
       IPAddress, 9876);
       clientSocket.send(sendPacket);

       DatagramPacket receivePacket=new DatagramPacket(receiveData, receiveData.length);
       clientSocket.receive(receivePacket);

       String modifiedSentence=new String(receivePacket.getData(), 0, receivePacket.getLength()).trim(); // trim to remove padding spaces

       System.out.println("FROM SERVER: " + modifiedSentence);

       clientSocket.close();
       }
       }
```

**Step 3: Save and exit (Nano).**

- Press **Ctrl+O** to write out.
- Press **Enter** to confirm the filename.
- Press **Ctrl+X** to exit Nano.

**Run the program:**

Compile both files:
```bash
javac UDPServer.java
javac UDPClient.java
```
Terminal 1:
```bash
java UDPServer
```
Terminal 2 (same folder):
```bash
java UDPClient
```
Enter text in the client; press Ctrl+C in the server terminal when finished.


### Program 8: RSA encryption and decryption

**[RSA.java](08-rsa/RSA.java)**

**Commands (type this first in the terminal):**

```bash
nano RSA.java
```

**Step 2: Copy and paste this code.**

```java
import java.io.BufferedReader;
      import java.io.InputStreamReader;
      import java.io.IOException;
      import java.math.BigInteger;
      import java.util.Random;

      public class RSA {
        private BigInteger p, q, N, phi, e, d;
        private int bitlength = 1024;
        private Random r;

         public RSA() {
           r = new Random();
           p = BigInteger.probablePrime(bitlength, r);
           q = BigInteger.probablePrime(bitlength, r);
           System.out.println("Prime number p is " + p);
           System.out.println("Prime number q is " + q);
           N = p.multiply(q);
           phi = p.subtract(BigInteger.ONE).multiply(q.subtract(BigInteger.ONE));
           e = BigInteger.probablePrime(bitlength / 2, r);
           while (phi.gcd(e).compareTo(BigInteger.ONE) > 0 && e.compareTo(phi) < 0) {
              e = e.add(BigInteger.ONE);
           }
           System.out.println("Public key is " + e);
           d = e.modInverse(phi);
           System.out.println("Private key is " + d);
         }

         public RSA(BigInteger e, BigInteger d, BigInteger N) {
           this.e = e;
           this.d = d;
           this.N = N;
         }

         public static void main(String[] args) throws IOException {
           RSA rsa = new RSA();

             // Use BufferedReader instead of DataInputStream
             BufferedReader in = new BufferedReader(new InputStreamReader(System.in));

             System.out.println("Enter the plain text:");
             String testString = in.readLine(); // Read the input from the user

             System.out.println("Encrypting string: " + testString);
             System.out.println("String in bytes: " + bytesToString(testString.getBytes()));

             byte[] encrypted = rsa.encrypt(testString.getBytes());
             byte[] decrypted = rsa.decrypt(encrypted);

             System.out.println("Decrypting Bytes: " + bytesToString(decrypted));
             System.out.println("Decrypted string: " + new String(decrypted));
         }

         private static String bytesToString(byte[] encrypted) {
            StringBuilder test = new StringBuilder();
            for (byte b : encrypted) {
               test.append(Byte.toString(b)).append(" ");
            }
            return test.toString().trim();
         }

         public byte[] encrypt(byte[] message) {
           return (new BigInteger(message)).modPow(e, N).toByteArray();
         }

         public byte[] decrypt(byte[] message) {
           return (new BigInteger(message)).modPow(d, N).toByteArray();
         }
}
```

**Step 3: Save and exit (Nano).**

- Press **Ctrl+O** to write out.
- Press **Enter** to confirm the filename.
- Press **Ctrl+X** to exit Nano.

**Run the program:**

```bash
javac RSA.java
java RSA
```
Enter short ASCII plain text when prompted.


### Program 9: Leaky bucket congestion control

**[lab7.java](09-leaky-bucket/lab7.java)**

**Commands (type this first in the terminal):**

```bash
nano lab7.java
```

**Step 2: Copy and paste this code.**

```java
import java.util.Scanner;
       import java.lang.*;
       public class lab7 {
       public static void main(String[] args)
       {
       int i;

       int buck_rem=0,buck_cap=4,rate=3,sent,recv;
       Scanner in = new Scanner(System.in);
       System.out.println("Enter the number of packets");
       int n = in.nextInt();
       int a[] = new int[n + 1];
       System.out.println("Enter the packets");
       for(i=1;i<=n;i++)
       a[i]= in.nextInt();
       System.out.println("Clock \t packet size \t accept \t sent \t remaining");
       for(i=1;i<=n;i++)
       {
       if(a[i]!=0)
       {
       if(buck_rem+a[i]>buck_cap)
       recv=-1;
       else
       {
       recv=a[i];
       buck_rem+=a[i];
       }
       }
       else
       recv=0;
       if(buck_rem!=0)
       {
       if(buck_rem<rate)
       {sent=buck_rem;
       buck_rem=0;
       }
       else
       {

       sent=rate;
       buck_rem=buck_rem-rate;
       }
       }
       else
       sent=0;
       if(recv==-1)
       System.out.println(+i+ "\t\t" +a[i]+ "\t dropped \t" + sent +"\t" +buck_rem);
       else
       System.out.println(+i+ "\t\t" +a[i] +"\t\t" +recv +"\t" +sent + "\t" +buck_rem);
       }
       }
}
```

**Step 3: Save and exit (Nano).**

- Press **Ctrl+O** to write out.
- Press **Enter** to confirm the filename.
- Press **Ctrl+X** to exit Nano.

**Run the program:**

```bash
javac lab7.java
java lab7
```
Enter the number of packets and their sizes.


## Transcription notes

The lab PDF's nine experiments and filenames are preserved. Minor text/syntax corrections include the AWK spelling/block layout, ping drop counting and second ping class, consistent Ethernet trace file names and closing plot files, optional visualization launches, the TCP loopback address, UDP packet lengths and wrapped comment, unreachable-vertex guard, RSA increment assignment, and dynamic leaky-bucket array size. TCP/UDP servers are limited to localhost for lab use. The UDP source is an uppercase echo program as shown in the PDF. Simulation output varies with runtime parameters. NS-2 and Java execution were not available in the conversion environment; the code is provided as a study transcription rather than a verified execution result.
