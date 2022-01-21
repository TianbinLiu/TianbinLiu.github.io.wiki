## List of tech terms required to show year-to-date competency:

* Binary/Hexadecimal, Bit, Nibble, Byte
1. Binary: the base used for the most basic computer calculations. a group of bits "1" and "0"
2. Hexadecimal: the base used for color codes.
3. Bit: "1" and "0".
4. Nibble: 4 bits become nibble. For example, 1100.
5. Byte: 8 bits become a byte, 1024 bytes become 1 kb.

* Data, Data Abstraction
1. Data: information that is stored in the computer
2. Data abstraction: Hide/simplify data for users easier to view. For example, Lists allow for data abstraction

* Lossless/Lossy Compression
> **Lossless compression** can store all the original data but **lossy compression** will lose some of the original data. They both can decrease the size of the file and **lossy compression** can decrease more size of the file than **lossless** but will lose some of the original data. For example, if we have 111100000110, we can decrease the length to be like 41502110(because we have four continuous 1 so we can write like 41 and five continuous 0 can be written like 50). That is an example of **lossless compression** and it doesn't lose any original data.

* Metadata
1. Metadata is the data about data and change(delete) metadata will not change the data. And we can use it to find, organize, and manage information of data by providing additional information.

* Computer Network, Parallel/Distributed computing
1. Computer network: a type of computing system which allows sending and receiving data from different computer devices which connect to the network. The internet is built on the computer network.
2. Parallel computing: This allows one computer device to divide one large program into several smaller programs so that the computer device can spend less time running the program by running several smaller programs at the same time. For example, If there are three programs, one needs to spend 20 minutes to run, one needs to spend 30 minutes, and the last one needs to spend 50 minutes. Parallel computing allows the device to run them at the same time. So we only need to spend 50 minutes to run the whole program. But if we don't use parallel computing and choose to run each program individually, we will need to spend 20+30+50=100 minutes to run the whole program.
3. Distributed computing: This allows multiple computer devices to run the same program. Which is used when the program cannot run by one device.

* Protocol, TCP/IP, HTTP, GET, POST
1. Protocol
1. TCP/IP: Every device which connects to the network has an IP.
1. HTTP:  An application protocol for distributed, collaborative, hypermedia information systems. (HTTP stands for Hypertext Transfer Protocol)
1. GET: Run the program.
1. POST: 

* Library, Dependencies, Import
1. Library: a collection of functions that you can use in your own program, for example, if you want to use random numbers in your list. You can just type _ran(list)_ which saved much time. 
2. Dependencies: A program depends on another program, for example, if we use flash to build a game, then the game cannot leave the flash environment(like google had banned flash which cause the flash game cannot run on google, or If your computer doesn't have flash, then you can't run the flash game). Or If my website's function is based on an API of another website, and the website was banned, the API will not work which causes my website doesn't work too. That is dependencies.
3. Import: allows users to transfer data from one to another object. For example, in the Blender, we can see a button name import, and it allows users to transfer the 3D model from one program to another. And we can also see the word "Import" in many places like some websites or software.

* [Web API](https://github.com/TheRadRabbidRabbit/Team-Lovelace/blob/main/templates/about_us/tianbin.html#:~:text=%3Cscript%3E-,var%20joke%20%3D%20%5B,%7D,-%7D), REST, FETCH, Async, Request, Response
1. Web API: full name-Application program interface, an interface that helps programmers to interact with their products.

* Blueprints
1. Blueprints: this allows programmers to separate some of the functions from main.py to a new python file which made the code cleaner and easier to edit. 

* MVC
1. MVC: full name-"model, view, control". Something describes the relationships between viewer/user and web controller. 

* Code Sequence, Procedures/Functions, Procedural Abstraction
1. Procedures is a named group of programming instructions or codes, that may have parameters and return values. It is used to solve problems.
2. Procedural Abstraction is one common type of abstraction that provides a name for the process. For example, if a process is used to calculate the average grade and contains programming instructions. The procedural abstraction is to give this process a name like AverageGrade, And we can use this process to solve a large problem by inputting the name, not typing the programming instructions again, which helps manage complexity.

* OOP, Class, Attribute, Method, Object


* [CRUD](https://github.com/TheRadRabbidRabbit/Team-Lovelace#:~:text=Commit%20time-,crud,-Update%20search%20formatting)
1. CRUD: full name-"Create, Read, Update, Delete". For example, I **create **a list with numbers, and **read **the numbers of the list, and I can **update**(add) a new number into the list, and also I can * delete the number of the list.

* Sort, Search-Linear/Binary
1. Sort: If we have a list of random numbers, the sort is used to order the number from lowest to highest. (The sort can be used in binary search).
2. Linear search: If we have a list of numbers 1 to 100, and we need to search the number 49, the linear search allows us to search from the beginning of the list to the end which means we need to search for 49 times to search the number.
3. Binary search: If we have a list of numbers 1 to 100, and we need to search the number 49, the binary search allows us to search from the middle of the list which is 50. And because 49 is less than 50, so we delete the number 50 to 100 and search again from the middle of the rest of the list which is 25. And then search again to get 37, and then search again to get 43, and then 46 and then 48 and finally 49. And we only need to search for 7 times. So most of the time, binary search is faster than linear search.