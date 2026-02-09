# **Common Real-World Scenarios While Managing a Web Application on AWS EC2 (Apache)**

Managing a web application on AWS EC2 using Apache may look simple at first, but in production you can face multiple issues across compute, network, security, and application layers. This blog covers **practical scenarios**, their **symptoms**, **root causes**, and **how to troubleshoot them effectively**.

---

## **1. Website Fails to Load in Browser**

### **Problem**

Users are unable to access the website.

### **What You Observe**

* Browser shows *“This site can’t be reached”*
* Page keeps loading and eventually times out

### **Why It Happens**

* EC2 instance is stopped or terminated
* Apache service is not running
* Public IP changed after instance restart

### **How to Fix**

* Start the EC2 instance
* Restart Apache
* Allocate and attach an **Elastic IP** to avoid IP changes

---

## **2. Apache Installed but Not Serving Pages**

### **Problem**

Apache is installed but the site doesn’t load.

### **What You Observe**

* `apache2` service is inactive or failed
* Port 80 is unreachable

### **Why It Happens**

* Apache stopped due to configuration errors
* Failed updates or permission issues

### **How to Fix**

* Restart Apache service
* Check Apache error logs
* Fix configuration issues before restarting

---

## **3. Firewall Blocking HTTP Traffic (UFW Issue)**

### **Problem**

Apache is running but still inaccessible.

### **What You Observe**

* Apache status is active
* No response on port 80

### **Why It Happens**

* UFW firewall is enabled
* HTTP traffic is not allowed

### **How to Fix**

* Allow Apache or port 80 in UFW
* Reload firewall rules

---

## **4. Insufficient Disk Space on EC2**

### **Problem**

Application stops responding suddenly.

### **What You Observe**

* Apache fails to restart
* File uploads and logs fail
* System shows “No space left on device”

### **Why It Happens**

* Log files grow continuously
* Root EBS volume is too small

### **How to Fix**

* Clean old log files
* Increase EBS volume size
* Restart services after freeing space

---

## **5. Security Group Rules Misconfigured**

### **Problem**

Website is unreachable from outside AWS.

### **What You Observe**

* Apache works locally
* External access fails

### **Why It Happens**

* Port 80 or 443 not allowed in security group
* Incorrect source IP range

### **How to Fix**

* Allow inbound traffic on required ports
* Verify security group attached to the instance

---

## **6. Changes Not Reflecting After Deployment**

### **Problem**

Updated web content is not visible.

### **What You Observe**

* Old page still loads
* New files appear correct on server

### **Why It Happens**

* Browser cache
* Files placed outside Apache document root

### **How to Fix**

* Clear browser cache or use incognito mode
* Verify files exist in `/var/www/html`
* Restart Apache if needed

---

## **7. Unexpected EC2 Reboot or Downtime**

### **Problem**

Website goes down without notice.

### **What You Observe**

* Instance restarted
* Public IP changed

### **Why It Happens**

* AWS host maintenance
* Manual reboot
* Instance health issue

### **How to Fix**

* Use Elastic IP
* Enable CloudWatch alarms
* Consider Auto Scaling for production

---

## **8. EC2 Instance in Private Subnet**

### **Problem**

Website is unreachable from the internet.

### **What You Observe**

* Instance runs fine
* No external connectivity

### **Why It Happens**

* Instance launched in a private subnet
* No public IP assigned

### **How to Fix**

* Move instance to a public subnet
* Assign public or Elastic IP
* Ensure route to Internet Gateway exists

---

## **9. Internet Gateway Missing or Detached**

### **Problem**

Instance cannot access the internet.

### **What You Observe**

* Website not accessible
* Outbound traffic fails

### **Why It Happens**

* Internet Gateway not attached to VPC
* Route table missing default route

### **How to Fix**

* Attach Internet Gateway to VPC
* Add route `0.0.0.0/0 → IGW`

---

## **10. Route Table Issues**

### **Problem**

Traffic doesn’t reach EC2 instance.

### **What You Observe**

* Security groups look correct
* Network still fails

### **Why It Happens**

* Subnet route table misconfigured

### **How to Fix**

* Associate correct route table with subnet
* Verify route to Internet Gateway

---

## **11. Network ACL Blocking Traffic**

### **Problem**

Website still unreachable despite correct security group.

### **What You Observe**

* Intermittent or no access
* SSH or HTTP blocked

### **Why It Happens**

* NACL denies inbound or outbound traffic

### **How to Fix**

* Allow required ports in NACL
* Ensure both inbound and outbound rules exist

---

## **12. Apache Permission Issues**

### **Problem**

Website shows *403 Forbidden* error.

### **What You Observe**

* Apache running
* Access denied error

### **Why It Happens**

* Incorrect file or directory permissions
* Wrong ownership of web files

### **How to Fix**

* Set correct permissions on `/var/www/html`
* Assign ownership to `www-data`

---

## **13. High CPU or Memory Usage**

### **Problem**

Website becomes slow or unresponsive.

### **What You Observe**

* High CPU usage
* Apache processes consuming memory

### **Why It Happens**

* Insufficient instance size
* Traffic spikes
* Memory leaks

### **How to Fix**

* Monitor using CloudWatch
* Upgrade EC2 instance type
* Enable Auto Scaling

---

## **14. SSL/HTTPS Not Working**

### **Problem**

Website works on HTTP but fails on HTTPS.

### **What You Observe**

* Browser security warning
* HTTPS connection fails

### **Why It Happens**

* SSL certificate expired or missing
* Port 443 not allowed

### **How to Fix**

* Renew SSL certificate
* Allow port 443 in security group
* Restart Apache

---

###  **Pro Tip: Troubleshoot in Reverse Engineering Order**

When a web application is down, don’t panic and don’t jump straight into code.
**Always troubleshoot by working backward from the user’s experience to the server internals.**

---

###  Reverse Engineering Troubleshooting Flow

1. **User Level**

   * Is the website reachable in the browser?
   * Error message, timeout, or blank page?

2. **DNS Level**

   * Is the domain resolving to the correct IP?
   * Has the public IP changed?

3. **Network Level**

   * Security Group rules
   * Network ACL rules
   * Route table and Internet Gateway
   * Public vs private subnet

4. **Instance Level**

   * EC2 instance running?
   * Public or Elastic IP attached?
   * CPU, memory, disk usage

5. **OS & Firewall Level**

   * UFW / firewalld rules
   * Port 80 / 443 listening

6. **Service Level**

   * Apache running?
   * Correct port and DocumentRoot?
   * VirtualHost configuration

7. **Application Level**

   * Files in correct directory?
   * Permissions and ownership?
   * Recent deployment changes?

8. **Logs & Metrics**

   * Apache access & error logs
   * System logs
   * CloudWatch metrics

---

