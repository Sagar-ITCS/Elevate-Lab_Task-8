# **Task 8 Report**


### **Tool: Anonsurf**

**Anonsurf** is a tool available in Parrot OS (and other penetration testing Linux distributions) that routes all system traffic through the **Tor network**, acting as a type of anonymizing VPN. It provides privacy by hiding the real IP address and encrypting communication paths.

---

### **VPN Setup Steps (Using Anonsurf)**

1. **Launch Terminal in Parrot OS**

2. **Check Anonsurf Availability**

   ```bash
   anonsurf help
   ```

![Anonsurf Help](images/1_Anonsurf_help.png)

   This displays available options like start, stop, restart, and status.

3. **Start Anonsurf Service**

   ```bash
   sudo anonsurf start
   ```
![Anonsurf Start](images/2_Anonsurf_start.png)

   * This command routes all system traffic through Tor.
   * It flushes DNS to prevent leaks and changes system-wide network configuration.

4. **Verify Anonsurf is Running**

   ```bash
   anonsurf status
   ```
![Anonsurf Status](images/3_Anonsurf_status.png)


   * If active, it will confirm that all traffic is redirected through Tor.

5. **Check New IP Address**
   Open a browser (like Firefox or Brave) and visit:
   [https://whatismyipaddress.com/](https://whatismyipaddress.com/)

   * This confirms whether the traffic is being routed through the Tor network.

   * For Speed Test:
   [https://speedtest.net/](https://speedtest.net/)


---
IP address and Speed before VPN Connection:



![IP Address and Speed Test before VPN Connection](images/5_IP_Address_before_VPN.png)

--- 

IP address and Speed after VPN Connection:

* IP Address:

![Speed Test after VPN Connection](images/5_IP_Address_after_VPN.png)


* Speed Test 

![IP address and Speed Test after VPN Connection](images/5_Speed_after_VPN.png)


6. **Stopping Anonsurf**

   ```bash
   sudo anonsurf stop
   ```

![Anonsurf Status](images/4_Anonsurf_stop.png)

   * This restores normal network connections.

---

### **Connection Status**

* After starting **Anonsurf**, the system IP was successfully changed, confirming traffic redirection.
* A check on [https://whatismyipaddress.com/](https://whatismyipaddress.com/) verified that the connection was anonymized through Tor nodes.
* DNS leak tests confirmed no real IP leaks occurred.

---

### **Conclusion**

Using Anonsurf, we achieved VPN-like protection by anonymizing traffic through the Tor network. This ensures:

* Hidden real IP address (privacy)
* Encrypted communication routes (security)
* Protection against tracking and surveillance

While Anonsurf provides strong anonymity, it may be slower than traditional VPNs due to Tor’s relay-based routing.


