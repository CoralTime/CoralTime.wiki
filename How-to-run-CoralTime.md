##  Step 1: Install [Visual Studio 2017](https://www.visualstudio.com/downloads/ )
Choose ASP.NET and wev development Workload

![step1](https://i.imgur.com/xbTYThN.png)

##  Step 2: Install [NodeJS](https://nodejs.org/en/)
Use LTS Version 
(example: C:\Program Files\nodejs) 

##  Step 3: Clone [Repository](https://github.com/CoralTime/CoralTime.git) 
git clone https://github.com/CoralTime/CoralTime.git

##  Step 4: Additional Setup:
1. Open Visual Studio: Tools -> Options -> Projects and Solutions -> Web Package Management -> External Web Tools
1.1. Put path where you install NodeJS (example: C:\Program Files\nodejs) 
1.2. Set this path to the first place in this list: 
        A. Create New Path.
	B. Fill path where you install NodeJS (example: C:\Program Files\nodejs)
	C. Put up your row with NodeJS path at the first position by means of an arrow up

![VS Setup NodeJs](https://i.imgur.com/3QmOw40.png)

2. Open Visual Studio: Tools -> Extensions and Updates. 
   2.1. Install [NPM Task Runner](https://marketplace.visualstudio.com/items?itemName=MadsKristensen.NPMTaskRunner)  
     
![Install NPM Task Runner](https://i.imgur.com/sJTNF1d.png)

3. Open Project in VS by next path: \backend\CoralTime.sln
3.1. Solution Explorer  -> package.json -> Task Runner Explorer.

![Task Runner Explorer](https://i.imgur.com/9xwSTJg.png)

3.2. Run **1_NpmInstall ** - Install NPM into local fronend folder;
3.3 Build Frontend: **2_BuildFrontEnd **
* If all the scripts have successfully completed, you will see the next message «Process terminated with code 0.»

![npm install](https://i.imgur.com/8LmO8eW.png)


