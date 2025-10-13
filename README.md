# Linux Project: System Health Check Report

* This project is about generating a quick **system health snapshot** using linux command line tools.
* The idea is to collect basic system info (date, kernel,memory,disk,processes and network).

## Objective

Create a comprehensive system health report on a Linux machine usong simple linux commands.
The report should include system details,usage stats and top processes, all stored inside a single directory. 
Finally the directory is compressed into a `tar.gz` file for easy sharing


---

## Tasks Breakdown

1. **Create a Directory for reports**
	In the Home directory , created the directory called `system_reports`.All files are created inside this directory.

2. **Generate report files**
	-Current date and time
	-System kernel version and architecture
	-Memory usage
	-Disk Usage of mounted filesystems
	-Top 10 running processes (sorted by CPU)
	-Network interface information

3. **Compress for sharing**
	Archive the whole system_report directory into `System_report.tar.gz`


---

## Commands Used

**1. Create a directory for reports**

         mkdir ~/system_report


**2. Capture current date and time**

         date > ~/system_report/date_time.txt

**3. Save System info (kernel version and  architecture)**

         uname -a > ~/system_report/system_info.txt

**4. Memory usage**

       free -h > ~/system_report/memory_usage.txt

** 5. Disk usage**

       df -h > ~/system_report/disk_usage.txt

** 6. Top 10 processes by CPU**

		ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%cpu | head -11 > ~/system_report/top_processes.txt

** 7. Network information**

       ip a > ~/system_report/network_info.txt

** 8. Compress the Directory**

        tar -czvf system_report.tar.gz ~/system_report

---

# Verification

After running the commands:

Open ~/system_report/ → it should have 6 files.

Check ~/system_report.tar.gz → compressed version exists.


---

# Example Output Files

**date_time.txt** → contains timestamp of report creation.

**system_info.txt** → contains kernel name, hostname, kernel version, Build Number, Machine hardware name, processor type, Hardware platform and Operating System.

**memory_usage.txt** →>contains total RAM, used RAM memory,unused memory, shared memory between process, buff/cache and available memory.

**disk_usage.txt** → contains Filesystem, size , used, available space, Use% percentage and where the directory is mounted.

**top_processes.txt** → contains -e(every), -o(customize the columns) - Pid(process ID),ppid(parent process ID), cmd(command that launched it), %mem (memory usage in %), %cpu (CPU usage in %) and then sort the cpu% in decending order shows the top 10 processes.

**network_info.txt** → contains interfaces like loopback interface(lo) has IPv4,IPv6,subnets,Flags,MTU(Maximum Transmission Unit) and Link layer info and another network interface.

---

#Author

**Ruby Fathima, A.**
