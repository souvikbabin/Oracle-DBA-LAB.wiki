

# Installation of ASM

## Steps needed for the installation of ASM

1. Creation of Machine 

2. Operation System installation- 7.9 or 9.5(the latest version)

[In 7.9 we will install ASM using **asmlibs** utiliy]

[In 9.5 or higher we will install ASM using **udev**]

3. Prerequisites for Grid 

4. Configure oracle ASM

5. Install the software

6. Configure the ASM Disk group

7. Install the Oracle Software

8. Install the Database

## How to check the Operating System version that is installed?
code: `cat /etc/os-release`

<img width="555" height="421" alt="image" src="https://github.com/user-attachments/assets/9600eb87-3e40-4e22-8526-5d64f7390b6a" />

## How to check the my name kernel version of this Oracle LINUX?
code: `uname -a`

**or**

code: `uname -r`

<img width="1317" height="125" alt="image" src="https://github.com/user-attachments/assets/fcc72c97-5d4a-469d-8853-8b7eb86fed46" />

## How to check the number of CPU's?
code: `lscpu`

<img width="1591" height="574" alt="image" src="https://github.com/user-attachments/assets/386600bf-a930-47f6-a9c3-1f157e019029" />

## How to check the memory?
code: `free -g`

[g is for GB (Giga Bytes) ]

<img width="833" height="112" alt="image" src="https://github.com/user-attachments/assets/b828e499-ba7a-44b6-a510-eac733057533" />

As you can see the total memory allocated is 3GB.  

## Prerequisites for ASM using ROOT user

For logging in as root user code: `su root`

[password is oracle]

<img width="868" height="62" alt="image" src="https://github.com/user-attachments/assets/65e452a9-8001-479e-8368-fb31dcc6ae47" />


### 1. Preparing your LINUX system for installing Oracle Database 19c

This code is a pre-installation package provided by Oracle to prepare your Linux system for installing Oracle Database 19c (and ASM/Grid as well).

code: `yum install -y oracle-database-preinstall-19c`

<img width="947" height="97" alt="image" src="https://github.com/user-attachments/assets/d1227f60-e68f-4c00-8459-e69c9669103f" />

### 2. Installation of Prerequisites of Oracle ASM required since we are using asmlibs utility

code: `yum -y install oracleasm*`

This will install the oracle ASM support and many libs function. This will also create the libs services

<img width="1684" height="749" alt="image" src="https://github.com/user-attachments/assets/a1f023fe-33cb-4ffd-bac1-73319e62bcaa" />

### 3. Installation of Kmod function

code: `yum -y install kmod-oracleasm*`

<img width="1621" height="723" alt="image" src="https://github.com/user-attachments/assets/07f09cb6-d197-4682-be9e-93c97ce306db" />

## Creation of necessary users and group for ASM

Open a new tab and make these groups for ASM

code: `groupadd -g 54327 asmdba`

code: `groupadd -g 54328 asmoper`

code: `groupadd -g 54329 asmadmin`

<img width="597" height="82" alt="image" src="https://github.com/user-attachments/assets/62b5f87b-b81a-4522-8f21-fb3fcb5bdf6e" />

## Add  asmdba as secondary group to Oracle user

code: `usermod -a -G asmdba oracle`

This command adds the user oracle to the ASM DBA group so that the Oracle database user can access ASM disk groups.

<img width="571" height="104" alt="image" src="https://github.com/user-attachments/assets/aebd5ecb-6169-4d93-9e6d-73931c40dcca" />

## Creation of GRID user

code: `useradd -u 54331 -g oinstall -G dba,asmdba,asmoper,asmadmin,racdba grid`

[**-g oinstall** indicates primary group and **-G dba,asmdba,asmoper,asmadmin,racdba** indicates secondary group and **grid** will be the user.]

<img width="1061" height="62" alt="image" src="https://github.com/user-attachments/assets/e94ae4c1-cd8f-4ef3-83f6-7d0fac8702c0" />

## Set password for Oracle and Grid user

Now we have two users oracle and grid

### Setting oracle user password:-

code: `passwd oracle`
Password: oracle

### Setting grid user password:-

code: `passwd grid`
Password: oracle

<img width="611" height="258" alt="image" src="https://github.com/user-attachments/assets/a1c0388a-7cd3-4614-be1d-8c1ddcd3154e" />

## Creating directories

We need to create two directories because we have both oracle software and grid software. Grid infrastructure is a software needed for the installation of ASM, plus the database software is needed to create databases. That is why we need two directories to store these two software.

### Create the Directories for Oracle Database installation and changing the ownership

code: `mkdir -p /u01/app/oracle`

code: `mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1`

code: `chown -R oracle:oinstall /u01`

<img width="778" height="135" alt="image" src="https://github.com/user-attachments/assets/347057f4-1f8b-45fa-9c98-7c11dc4df30c" />

### Create the Directories for Oracle Grid installation and changing the ownership

code: `mkdir -p /u01/app/grid/product/19.0.0/grid`

code: `chown -R grid:oinstall /u01/app/grid`

code: `chmod -R 755 /u01`

<img width="747" height="103" alt="image" src="https://github.com/user-attachments/assets/3289e1cf-5e97-4505-84ec-7a59d5a61658" />

<img width="460" height="53" alt="image" src="https://github.com/user-attachments/assets/f6af04f6-86c5-47a6-bb70-6f50c3e6cc57" />


Now check the owner of the directories.

code: cd /u01

code: ll

code: cd app

code: ll

<img width="777" height="372" alt="image" src="https://github.com/user-attachments/assets/715c3a25-de9b-4513-955f-e3f0c2d4fe22" />

## Configure oracle ASM

code: `oracleasm configure -i`

<img width="855" height="415" alt="image" src="https://github.com/user-attachments/assets/22abbd4e-2722-4ea6-98f3-7352744c66be" />

## Load / initiate Oracle ASM

code: `oracleasm init`

<img width="440" height="80" alt="image" src="https://github.com/user-attachments/assets/2764028b-663e-4163-b2d5-32ef3999115c" />

Shutting down mobaxterm 

code: `init 0
`
<img width="368" height="37" alt="image" src="https://github.com/user-attachments/assets/30b89912-cf2e-481e-8a94-af2bf639ede2" />

## Creating Disk

To create database we restart the VMbox in dollar prompt type: `reboot`

Step 1: Go to the closed VMbox and right click on the machine and then click on setting .

<img width="1138" height="860" alt="image" src="https://github.com/user-attachments/assets/eeab05f4-38fc-45f1-9c7c-87b33fe870ce" />

Step 2: Go to Storage and in storage go to **controller: SATA** and click on add Hard Disk.

<img width="1051" height="657" alt="image" src="https://github.com/user-attachments/assets/b0c86097-3e1d-4f9f-a1f1-6402913c677d" />

Step 3: A new Hard Disk Selector dialogue box will appear.

<img width="1060" height="925" alt="image" src="https://github.com/user-attachments/assets/4b01cd7f-354c-4aba-80fc-73455eb9da0b" />

Next click on Create Disk.

<img width="1060" height="925" alt="image" src="https://github.com/user-attachments/assets/c514a1f0-f6f2-418f-ab7e-b03dbbfcde96" />

Give Disk Size 30 GB and click on the option Pre allocate full size and click on finish.

<img width="1007" height="840" alt="image" src="https://github.com/user-attachments/assets/a9481403-78e4-4c22-b1b9-7b4598ba7b34" />

Once the disk is created you will get a dialogue box like this.

<img width="967" height="891" alt="image" src="https://github.com/user-attachments/assets/b48d91d8-aed9-410f-9e86-f1a02caf10d9" />

Click on the non attached disk and click on choose.

<img width="974" height="907" alt="image" src="https://github.com/user-attachments/assets/cba4b502-fd19-4b9d-a6a0-9114ec2e6313" />

Then click on OK.

<img width="1008" height="651" alt="image" src="https://github.com/user-attachments/assets/14ac95ca-9cf8-4ba3-b48e-c016b9635d30" />

## Format the newly added disk

Step 1: Restart the VMBox in Mobaxterm login as root user.

code: 
```
su root
```

Step 2: Now we start formatting the disk.

Write this command to list down all the disk in the servers.

code: 

```
fdisk -l
```
<img width="1112" height="713" alt="image" src="https://github.com/user-attachments/assets/75203f69-d445-47dc-8706-93bed325f462" />

As you can see this is the new 30 GB that we added is named sdb and is under dev.

Step 3: Configuring Oracle ASM.

code: 

```
oracleasm configure -i
```

The main user of this oracle asm disk will be grid so we put **grid**. The primary group will be oinstall so we put **oinstall**. This changes will only affect when we reboot so enter **y**.

<img width="833" height="320" alt="image" src="https://github.com/user-attachments/assets/f7241238-8805-4db8-9a0f-62a69253581e" />

Step 4: Now we partition the disk.

code: 

```
fdisk /dev/sdb
```
Since we are partitioning the new disk in file location /dev/sdb , our code is `fdisk /dev/sdb`

<img width="1106" height="814" alt="Screenshot 2026-02-14 214438" src="https://github.com/user-attachments/assets/304e0651-e10a-4ee1-a4db-960b3dea6d50" />

<img width="901" height="388" alt="Screenshot 2026-02-14 214456" src="https://github.com/user-attachments/assets/4ce50c23-906a-4ce8-b2b0-ea59c7a600a6" />

As you can see we are partitioning the disk at 15 gb for each disk.

## Checking and creation of disk group.

Checking the disk group

code: 

```
oracleasm listdisks
```

<img width="475" height="51" alt="image" src="https://github.com/user-attachments/assets/bab474b9-d092-4a4c-a874-24551d425470" />

Since we don't have any disk group it is not showing any thing


Reinitialize oracle asm.

code:
```
oracleasm init
```
Now the creation of two diskgroup DATA and FRA.

code: 

```
oracleasm createdisk DATA /dev/sdb1
```
code:

```
oracleasm createdisk FRA /dev/sdb2
```

Since we are using this two disks.

<img width="886" height="77" alt="image" src="https://github.com/user-attachments/assets/fc6022d2-d2f8-4851-b897-6a57fde9c17e" />

The 'DATA' and 'FRA' from the code `oracleasm createdisk DATA /dev/sdb1` mean diskgroup name and '/dev/sdb1' mean our disk path.

Now check if the disk group has been created or not.

code:
```
oracleasm listdisks
```
<img width="657" height="407" alt="image" src="https://github.com/user-attachments/assets/f3862aaa-378f-4139-bfbd-339327a86f55" />

## Installing the Grid Infrastructure Binaries

Step 1: Go to the shared location i.e. the software file in Windows in it there is a grid binaries zip file. 

code: 
```
df -h
```

<img width="939" height="273" alt="image" src="https://github.com/user-attachments/assets/90faddf0-3ca6-4004-93c5-a9cfeee0babe" />

code: cd /media/sf_Software

code: ls -ltrh

code: cd Oracle19c

code: ls -ltrh

<img width="847" height="246" alt="image" src="https://github.com/user-attachments/assets/6bcbf8ce-3df7-4f70-b862-128a6f883a65" />

Step 2: Unzip the grid software in Grid home location.

code:
```
unzip -q -o LINUX.X64_193000_grid_home.zip -d /u01/app/grid/product/19.0.0/grid/
```



<img width="1100" height="75" alt="image" src="https://github.com/user-attachments/assets/17fd7042-2d91-40da-9a8c-87a17d707518" />

Step 3: After your unzipping is done check if your grid directory to check if everything has been done successfully or not.

code: cd /u01/app/grid/product/19.0.0/grid/

code: ls

<img width="1500" height="169" alt="image" src="https://github.com/user-attachments/assets/af4c8e0d-6347-4092-97d7-469efd719fe8" />

## Changing the ownership of Grid

Step 1: Go to grid location after unzip is complete. Change it's ownership from app location. 

code: cd /u01/app/

code: chown -R grid:oinstall grid 

<img width="655" height="190" alt="image" src="https://github.com/user-attachments/assets/3a04d45f-ad18-436a-bfc7-67a2b0daf248" />

<img width="636" height="125" alt="image" src="https://github.com/user-attachments/assets/95080808-a409-473b-b0e0-e84b95a41078" />

As you can see my grid directory ownership has been changed.

Step 2: Now to run the GUI we need to login as grid user, and execute a file called gridSetup.sh for the installation of ASM and Grid setup.

Create a new terminal and right click on it to edit terminal, and when you specify user say grid.

<img width="1071" height="686" alt="image" src="https://github.com/user-attachments/assets/278a1977-0a8c-43f8-9375-689e404ab32c" />

Now in this new terminal go to grid home location.

code: 
```
cd /u01/app/grid/product/19.0.0/grid/
```

<img width="760" height="566" alt="image" src="https://github.com/user-attachments/assets/d4c256af-7c55-466a-bec7-440ffe861cd8" />

As you can see we have the grid setup file called "gridSetup.sh" here. Now we run it.

code: ./gridSetup.sh

<img width="471" height="47" alt="image" src="https://github.com/user-attachments/assets/5b09aa64-263d-460c-b3f6-167ba43191b7" />

Step 3: After the gridSetup.sh file execution a new terminal is opened called "Oracle Grid Infrastructure 19c Installer".

<img width="1021" height="802" alt="image" src="https://github.com/user-attachments/assets/1b31c1bf-4d0a-45c2-8928-5b6d5555244b" />

In Configuration Options we will select "Configure Oracle Grid Infrastructure for a Standalone Server (Oracle Restart)" and then click Next.

<img width="1035" height="813" alt="image" src="https://github.com/user-attachments/assets/84bbf660-e2d4-4c7f-8887-e36756df8cb4" />

In Create ASM Disk Group give Disk group name that you have created. To find out disk group type.

code: oracleasm listdisks

<img width="469" height="84" alt="image" src="https://github.com/user-attachments/assets/fbce8182-0bb1-4562-99e3-89243b16a015" />

Set Data Disk group name as DATA and Redundancy as External.

<img width="1000" height="284" alt="image" src="https://github.com/user-attachments/assets/2387ba6a-4b18-43d1-be56-e09798905361" />

Click on Change discovery path and give the path '/dev/oraclasm/disks/*' and click ok.

<img width="1059" height="797" alt="image" src="https://github.com/user-attachments/assets/aef19d27-7c82-47cd-80c9-fede3bea131f" />

Select the Disk Path "/dev/oracleasm/disks/DATA" and then click on Next.

<img width="1000" height="783" alt="image" src="https://github.com/user-attachments/assets/2c96922a-2c57-4179-bf78-97d6f3b65f9f" />

Next in the Specify ASM Password step, select Use same passwords for these accounts, and then give password and confirm password as oracle.

<img width="1015" height="795" alt="image" src="https://github.com/user-attachments/assets/baa968d6-83e9-4d5d-b20c-440f61c2a13a" />

In Specify Management options step we won't select anything and click on Next.

<img width="1012" height="785" alt="image" src="https://github.com/user-attachments/assets/e14f8306-ae65-4e98-829b-035e296f5820" />

In operating system group step we won't configure anything and select Next.

<img width="1016" height="813" alt="image" src="https://github.com/user-attachments/assets/82351a3e-5c30-4fce-a665-aa8a641804ab" />

In installation location step we won't change anything as Oracle base has already been set and click on next.

<img width="1032" height="832" alt="image" src="https://github.com/user-attachments/assets/e99bce6c-f60a-4cda-bbcd-042ff81198e1" />

In root script execution give the password to root user credentials i.e. oracle, but in any other organization we don't have root user password.

<img width="1001" height="799" alt="image" src="https://github.com/user-attachments/assets/b4d36c0e-fd85-45d7-8c04-92441e1de8f4" />

[Note:- In this case where we don't know root user password we open another terminal and code **root.sh**.

**Difference between orainstRoot.sh and root.sh?**
]

Now the Prerequisite checks are being done, if any warning comes and if they are fixable then select the Check that needs fixing and click on Fix and Check again button. Whatever comes up follow the instructions and fix it.

<img width="998" height="803" alt="image" src="https://github.com/user-attachments/assets/f9b5c6e1-2127-4754-acc5-12d26f12ec5a" />
<img width="688" height="342" alt="image" src="https://github.com/user-attachments/assets/3863335c-0076-41f2-a0e6-c7f2f1e1c88e" />

For this one we login as root user and execute this runfixup.sh file in the file location  "/u01/app/grid/product/19.0.0/grid" and in the grid directory "/tmp/GridSetupActions2026-0-16_01-02-58PM/CVU_19.0.0.0_grid/"

<img width="903" height="105" alt="image" src="https://github.com/user-attachments/assets/ea56e188-fe16-495a-af61-d7ca022a51d0" />

Now after as many fixes you have done, some Warning will still remain so select Ignore All. 

<img width="1005" height="791" alt="image" src="https://github.com/user-attachments/assets/9b5d9c32-df90-4307-89ec-d42d4f0016b3" />

Now it will ask if we are choosing to ignore some of the prerequisites for this installation. Select Yes.

<img width="1002" height="792" alt="image" src="https://github.com/user-attachments/assets/e91628d3-b6c6-4f21-9787-a2568b30d43d" />

Now in Summary select Install.

<img width="1001" height="797" alt="image" src="https://github.com/user-attachments/assets/b4170265-9995-4847-85ff-11bdcb65eb40" />

Now the installation has been initiated 

<img width="1005" height="786" alt="image" src="https://github.com/user-attachments/assets/0ea3c122-550e-43ca-9bc5-a1f9c37e7bce" />

While this is ongoing lets unzip db binaries.

Login as root user and go to the shared folder location i.e. sf_Software. 

<img width="951" height="923" alt="image" src="https://github.com/user-attachments/assets/d4289101-1b88-4771-93bf-2251b47be281" />

code: `ll`

Now this is our db binaries.

<img width="880" height="162" alt="image" src="https://github.com/user-attachments/assets/551fe01c-085d-4f4b-aa07-ea562ee230cc" />

Now unzip the db binaries in the required location.

code:
```
unzip -q -o LINUX.X64_193000_db_home.zip -d /u01/app/oracle/product/19.0.0/dbhome_1/
```

<img width="1222" height="94" alt="image" src="https://github.com/user-attachments/assets/2c7f6efe-c94b-4969-ba44-78bee9db7bd9" />

In Installation Product we can see our installation progress.

Now our Installation has been finished. So now click on Close.

<img width="1002" height="791" alt="image" src="https://github.com/user-attachments/assets/e6bb25ef-94db-424a-a2ec-606ab07ec5c4" />

You can check the grid terminal to verify if the installation has been completed or not.

<img width="1107" height="260" alt="image" src="https://github.com/user-attachments/assets/b64081f5-521d-4f04-8890-8c28039f45d3" />



# How to login to oracle ASM instance?

code: . oraenv

code: +ASM

code: sqlplus / as sysasm

<img width="814" height="322" alt="image" src="https://github.com/user-attachments/assets/09005353-a4d2-4a21-a44e-0f582776f53b" />

# How to check parameters of ASM?

Step 1: Set the Asm environment.

Step 2: Run the command for show parameter.

code: show parameter

<img width="1055" height="518" alt="image" src="https://github.com/user-attachments/assets/83364bd4-8f2e-44be-b62c-73fa48370eed" />

<img width="1241" height="849" alt="image" src="https://github.com/user-attachments/assets/d4d3fdc9-54fd-477d-b2e1-170241c84c0c" />

# How to check the spfile location of ASM?

code: show parameter spfile

<img width="833" height="138" alt="image" src="https://github.com/user-attachments/assets/40ccb694-46c7-462b-a3f4-ae391357cd38" />

# How to shutdown or stop ASM instance?

code: shu immediate

[It will stop the asm but its services will still be running. So we use a new stop command that is more preferred for stopping single instance.]

code: 
```
crsctl stop has
```

[has defines as **high avalability solution**]

For stopping Real Application Cluster (RAC)

code:
```
crsctl stop crs
```

[crs defines as **cluster registry services**]

<img width="1086" height="299" alt="image" src="https://github.com/user-attachments/assets/ae5c7d5b-c4cd-49de-836a-6a15dc36533a" />

# How to start ASM instance after closing it via **crsctl stop crs**?

code: 
```
crstctl start crs
```

# Prove that shu immediate command used for stopping ASM instance only stops ASM not its services?

Step 1: Shutdown the ASM.

code: shu immediate

Step 2: Next exit the SQL prompt and in $ prompt check if the ASM and it's services are running or not.

code: ps -ef|grep pmon

code: ps -ef|grep d.bin

<img width="992" height="494" alt="image" src="https://github.com/user-attachments/assets/4cb77636-34b9-4a26-afd5-8105bb7d53de" />

As you can see that ASM has been stopped  but it's services has not been stopped.

# How to find grid alert log?

Step 1: Login as grid user.

code: su - grid 

Step 2: Now use find command to find alert log.

code:
```
find /u01 -name alert*.log
```

<img width="1053" height="252" alt="image" src="https://github.com/user-attachments/assets/7f8f8ab7-9498-4229-a0aa-87d218bffae6" />

# How to open open a running alert log?

Step 1: Login as grid user.

code: su - grid 

Step 2 code: 
```
tail -100f /u01/app/grid/product/19.0.0/grid_base/diag/crs/localhost/crs/trace/alert.log
```

<img width="1867" height="638" alt="image" src="https://github.com/user-attachments/assets/e36c2269-a399-42a0-80b3-943394d3653c" />

# What does this command do "crsctl disable has" and how to enable it ?

code: 
```
crsctl disable has
```

<img width="694" height="88" alt="image" src="https://github.com/user-attachments/assets/47349466-f2b6-467a-8983-00b320f612c2" />


This command disables Oracle High Availability Services (HAS) from starting automatically during system boot. 
It is typically used when performing maintenance or configuration tasks in Oracle Grid Infrastructure or ASM environments.

code: 
```
crsctl enable has
```
<img width="742" height="95" alt="image" src="https://github.com/user-attachments/assets/d073c7fe-1b0d-494b-bdc3-649a8ba75f5a" />

# How to check if the HAS is online or not?

code: crsctl check has

<img width="609" height="82" alt="image" src="https://github.com/user-attachments/assets/0fa4b6e3-82aa-41d8-9545-d077977712e2" />

# Another way to check the disk groups and all utilizations?

code: asmcmd

Now you have entered ASMCMD prompt. Now to check the list of disk group command.

code: lsdg 

<img width="1409" height="104" alt="image" src="https://github.com/user-attachments/assets/f1fc9a5e-4095-46be-95ba-c69cef8f4ad5" />

# Another way to create Disk group if Disk is already present

**Ans:** We will create it via **asmca**

Step 1: Find the asmca file.

code: find /u01 -name asmca

<img width="748" height="118" alt="image" src="https://github.com/user-attachments/assets/13e33ceb-5c21-4fe3-9bbe-c975f3936202" />

Step 2: Go to this location.

code: cd /u01/app/grid/product/19.0.0/grid/bin/

Step 3: Execute asmca.

code: ./asmca

<img width="645" height="84" alt="image" src="https://github.com/user-attachments/assets/2fd71c37-a9f0-4879-937c-9e043bba41d7" />

Now this dialogue box will appear.

<img width="957" height="605" alt="image" src="https://github.com/user-attachments/assets/84f28c07-d53d-4433-835c-a30b1de7105f" />

Click on Disk group and click on create button.

<img width="961" height="607" alt="image" src="https://github.com/user-attachments/assets/9fe2e930-02f7-45fa-8f98-f9c351d2a327" />

In create disk group step type the Disk Group name as FRA and select Redundancy as External also choose the FRA disk group path and click OK.

<img width="960" height="600" alt="image" src="https://github.com/user-attachments/assets/890d7c1c-9242-4942-9261-e6faf914e26a" />

Now we have successfully created another disk group so now click on Exit button.

<img width="957" height="607" alt="image" src="https://github.com/user-attachments/assets/54964577-686d-41a6-b932-9839884aed31" />

now check if the disk group are added or not.

<img width="1404" height="123" alt="image" src="https://github.com/user-attachments/assets/56ec9ec3-4d2c-4f42-bff6-1c2c0825e1b6" />

As you can see a new FRA disk group has been added.

# Database installation.

Step 1: Login as root user.

<img width="395" height="57" alt="image" src="https://github.com/user-attachments/assets/0f00008d-4ed4-484f-a1be-9a99b679f879" />


Step 2: Go to the location.

code:  cd /u01/app/oracle/product/19.0.0/

Step 3: Change the ownership of directory dbhome_1 that is in 19.0.0 directory.

code: chown -R oracle:oinstall dbhome_1

<img width="684" height="194" alt="image" src="https://github.com/user-attachments/assets/4a767c74-ec28-4b19-a302-d4fbb010980d" />

Step 4: Open a new terminal as oracle user.

code: su - oracle

<img width="465" height="105" alt="image" src="https://github.com/user-attachments/assets/f19bf6b1-f62c-40ab-b033-1a9fa3257935" />


Step 5: Go to oracle home location.

code: cd /u01/app/oracle/product/19.0.0/dbhome_1/

Step 6: In oracle home location look for the file runInstaller.

code: ls

<img width="1852" height="213" alt="image" src="https://github.com/user-attachments/assets/55e955ab-7ed4-4309-a857-26cfb67301db" />

Step 7: Now run the installer file.

code: ./runInstaller

<img width="488" height="130" alt="image" src="https://github.com/user-attachments/assets/6ce8c092-5f54-45c0-8970-1f548c852bc3" />



<img width="1023" height="797" alt="image" src="https://github.com/user-attachments/assets/ff4f515f-c2f4-4588-a3ca-c287776ab7ea" />

<img width="1132" height="830" alt="image" src="https://github.com/user-attachments/assets/dbfba57d-f9f4-40c9-8bd2-7c023c6f3514" />

<img width="1097" height="821" alt="image" src="https://github.com/user-attachments/assets/303db33d-564e-4605-b5f6-8c0e12712a9e" />

<img width="1085" height="814" alt="image" src="https://github.com/user-attachments/assets/740756bc-f183-471c-9baa-7e376492207a" />

<img width="1081" height="834" alt="image" src="https://github.com/user-attachments/assets/adc7aba9-f551-491e-954b-3748aaf41923" />

<img width="1126" height="818" alt="image" src="https://github.com/user-attachments/assets/c7381993-e308-4e78-be2f-69d719ed530c" />

<img width="1143" height="827" alt="image" src="https://github.com/user-attachments/assets/341ee2a4-5b61-49a7-a206-fc1a24b21f8f" />

<img width="1048" height="817" alt="image" src="https://github.com/user-attachments/assets/0674994b-988f-4b2a-baa5-19c4bfad79eb" />

<img width="1060" height="815" alt="image" src="https://github.com/user-attachments/assets/1710ca0d-d9b5-49d9-b4d8-28c4f14adbc0" />

<img width="1021" height="808" alt="image" src="https://github.com/user-attachments/assets/66969164-986e-4f15-ac56-10da211c4fbb" />

<img width="1004" height="797" alt="image" src="https://github.com/user-attachments/assets/7854ba60-5abb-4f21-9aa6-6539cb6969e3" />

<img width="1050" height="802" alt="image" src="https://github.com/user-attachments/assets/2c143673-edc5-47d8-8c54-5566f5c22413" />

<img width="997" height="790" alt="image" src="https://github.com/user-attachments/assets/ca87b3a0-5332-45a6-93cd-7e88ca789137" />

<img width="1023" height="790" alt="image" src="https://github.com/user-attachments/assets/53ea6bba-22f3-4ce0-be46-e79216163093" />

<img width="1009" height="799" alt="image" src="https://github.com/user-attachments/assets/9f42fdfe-8862-4828-95b2-a244ae409ffa" />

<img width="1060" height="805" alt="image" src="https://github.com/user-attachments/assets/217b2157-dd3b-4455-aaa8-c8e8b18cdcb7" />

<img width="997" height="790" alt="image" src="https://github.com/user-attachments/assets/ab06c9b9-a2ae-4492-88e7-606fa99447d1" />

Once this is finished Database will be installed.
