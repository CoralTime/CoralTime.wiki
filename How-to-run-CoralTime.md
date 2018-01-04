##  Step 1: Install [Visual Studio 2017](https://www.visualstudio.com/downloads/ )
Choose ASP.NET and wev development Workload
![step1](https://i.imgur.com/xbTYThN.png)

##  Step 2: Install [NodeJS](https://nodejs.org/en/)
Use LTS Version 
(example: C:\Program Files\nodejs) 

##  Step 3: Clone [Repository](https://github.com/CoralTime/CoralTime.git) 
git clone https://github.com/CoralTime/CoralTime.git

##  Step 4: Additional Setup:
**Open Visual Studio: Tools -> Options -> Projects and Solutions -> Web Package Management -> External Web Tools**
1.1. Put path where you install NodeJS (example: C:\Program Files\nodejs) 
1.2. Set this path to the first place in this list: 
        A. Create New Path.
	B. Fill path where you install NodeJS (example: C:\Program Files\nodejs)
	C. Put up your row with NodeJS path at the first position by means of an arrow up
![VS Setup NodeJs](https://i.imgur.com/3QmOw40.png)