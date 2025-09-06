# Steps to Finish

### 1. Connect to an EC2 instance using Amazon EC2 Session Manager
### 2. Start and stop an EC2 instance by using the Amazon EC2 console
### 3. Change the Amazon EC2 instance type to a larger instance

---

## Instructions

### 1. Navigate to EC2 in the AWS Management Console
- Click on **Instances**

### 2. Connect to an EC2 instance using Amazon EC2 Session Manager
- Select the running instance and click on "Connect"
- On the **Connect to instance** page, under the **EC2 Instance Connect** section, review the connection settings
- Click the **Session Manager** tab and review the details
- Click on the **SSH client** tab and review the requirements for connecting through SSH
- Go back to the **Session Manager** tab, click **Connect**, and wait for the terminal window to open
- To provide root privileges to the current session, in the terminal window, at the command prompt, run the following command (type the command and press Enter):
  ```bash
  sudo -i
- To change to the application directory, run: 
  ```bash
  cd ../home/ec2-user/example_app
- To view the files in the sample_app directory, run:
  ```bash
  ls
- To check the instance log, run:
  ```bash
   tail -lf aws_compute_solutions.log
- Review the log details, close the terminal and return to EC2 console

### 3. Stopping the EC2 Instance
- On "Instance page" click on dropdown "Instance state" and choose "Stop instance"
- In the pop-up box, click on Stop 
- Review the success banner
- On the Details tab, after the instance state changes to Stopped, review the Public IPv4 address and DNS.They should both be empty.
  - You may need to wait 1-2 minutes then click the refresh button under the banner to see the empty settings. 

### 4. Change instance type and Startng again EC2
- With the instance still selected on "Instance page", click Actions → Instance settings → Change instance type.
- On the Change instance type page, select the new instance type from the drop-down menu (e.g., change from t2.micro to m4.large).
- Review the success message at the top and review after update instance type on "Instances" pag
- Click Apply to save the changes
- Once the instance type is updated, you will see a success message at the top.
- After the instance type is updated, go back to the Instance state dropdown, select Start instance, and confirm the action
- Once the instance is started, it will be running with the new instance type

