##  Step 1: Install [Visual Studio 2017](https://www.visualstudio.com/downloads/ )
Choose ASP.NET and wev development Workload

![step1](https://i.imgur.com/xbTYThN.png)

##  Step 2: Install [NodeJS](https://nodejs.org/en/)
Use LTS Version 
(example: C:\Program Files\nodejs) 

##  Step 3: Clone [Repository](https://github.com/CoralTime/CoralTime.git) 
git clone https://github.com/CoralTime/CoralTime.git

##  Step 4: Additional Setup:
1. **Open `Visual Studio: Tools -> Options -> Projects and Solutions -> Web Package Management -> External Web Tools`** <br />
1.1. Put path where you install NodeJS (`example: C:\Program Files\nodejs`) <br />
1.2. Set this path to the first place in this list: <br />
        * A. Create New Path.<br />
	* B. Fill path where you install NodeJS (`example: C:\Program Files\nodejs`)<br />
	* C. Put up your row with NodeJS path at the first position by means of an arrow up<br />

![VS Setup NodeJs](https://i.imgur.com/3QmOw40.png)

2. **Open `Visual Studio: Tools -> Extensions and Updates. `**<br />
   2.1. Install [NPM Task Runner](https://marketplace.visualstudio.com/items?itemName=MadsKristensen.NPMTaskRunner)  
     
![Install NPM Task Runner](https://i.imgur.com/sJTNF1d.png)

3. **Open Project in VS by next path: `\backend\CoralTime.sln`**<br />
3.1. `Solution Explorer  -> package.json -> Task Runner Explorer.`

![Task Runner Explorer](https://i.imgur.com/9xwSTJg.png)

3.2. Run ** `1_NpmInstall ` ** - Install NPM into local fronend folder;<br />
3.3 Build Frontend: **`2_BuildFrontEnd `**<br />
* If all the scripts have successfully completed, you will see the next message «Process terminated with code 0.»

![npm install](https://i.imgur.com/8LmO8eW.png)

3.4. Set CoralTime as StartUp Project (instead default IIS Express)
![StartUp Project](https://i.imgur.com/q1kiQsR.png)

##  Step 5: Create DBs
1. **Create CoralTime DB.**
Uncomment string for create DB in Startup.cs and check DefaultConnection in appsettings.json. <br />
Run Solution and wait for creation CoralTime Database and check it!

![CoralTime DB](https://i.imgur.com/ShaPgjr.png)

2.** Create CoralTimeTest DB.**
Change DefaultConnection in appsettings.json and in the Solution.<br />
Restart Solution and wait for creation CoralTimeTest database and check it!

![CoralTimeTest DB](https://i.imgur.com/xsbpCYv.png)

3.** Working Setting**<br />
Stop Solution. <br />
Comment string for create DB in Startup.cs and set DefaultConnection and TestConnection in appsettings.json. 

![working settings](https://i.imgur.com/gisOFip.png)

##  Step 6: Tests 
Before Solution fully running, you should check the CoralTime.Tests. <br />
Try to run Tests by TextExplorer and check results. Test results must be successfully.

![TextExplorer ](https://i.imgur.com/CTHAfW0.png)

**About Tests:**<br />
1.  «TestMethodNonAuth» try to check ping to your CoralTimeTests Db.<br />
2.  «TestMethodAuth» try to compare count of Members in the CoralTimeTests Db in table Members and your test custom value (2). <br />
*If you create database by next settings from defaultDBData.json:

![CoralTimeTests ](https://i.imgur.com/e7UGwor.png)

That you have next values in your CoralTime.Tests Db in Members table:

![CoralTime.Tests ](https://i.imgur.com/eYK7EXj.png)

##  Step 7: Run Solution.<br />
1. Run Solution and try to login using Login/Password for your User from defaultDBData.json:

![login](https://i.imgur.com/iRfjclj.png)

2. If your login is successful, you can add your first TimeEntry!

![calendar page](https://i.imgur.com/Wofffz7.png)

3. After successful adding, you can see:

![adding timeEntry](https://i.imgur.com/bamZmQH.png)

## Profit!