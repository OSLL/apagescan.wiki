# Overview
Program collects data about pages of the processes from device using tool written on C language. By given pid this tool creates a file by given path, which contains binary data about all pages of the process. Binary data contains pairs of numbers for each page: 

1. Uint64 number represents page frame number or swap offset (depending on present flag)
2. Uint32 number represents page flags as shown below.

# Flags data representation
![Flags data explanation](https://user-images.githubusercontent.com/31539612/63428750-f6324d00-c420-11e9-8de9-a98f6bca8985.jpg)

---
[Pagemap documentation](https://www.kernel.org/doc/Documentation/vm/pagemap.txt)