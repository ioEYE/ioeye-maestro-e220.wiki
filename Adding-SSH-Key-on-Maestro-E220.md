1. Fire a terminal-window on linux/windows machine and check if **.ssh/id_rsa.pub** (on linux) or **.ssh\id_rsa.pub** (on windows) file exists. If it exists, proceed directly to step 2.    
  
   If the file does not exist, enter the following command

   **ssh-keygen -t rsa**

   Keep pressing enter, **without typing anything else**

2. Open another terminal-window on linux/windows machine, and open the following file 

   **.ssh/id_rsa.pub** (linux)      
   **.ssh\id_rsa.pub** (windows)

3. Copy the entire content.

4. Fire a browser on windows/linux machine, type 192.168.1.1, and enter the credentials.

   ![](http://1dac1f67f0a67d31684d-120081c32843f34e0c4b9f3479c2a667.r87.cf2.rackcdn.com/fi-1.png)

5. Click on **System -> Administration** tab.

   ![](http://1dac1f67f0a67d31684d-120081c32843f34e0c4b9f3479c2a667.r87.cf2.rackcdn.com/ssh-1.png)

6. Paste the keys in the textbox in the **SSH-Keys** section, and then click **Save & Apply**.

   ![](http://1dac1f67f0a67d31684d-120081c32843f34e0c4b9f3479c2a667.r87.cf2.rackcdn.com/ssh-2.png)

7. Ensure that **Password authentication** is unchecked in **SSH Access -> Dropbear instance**.

   ![](http://1dac1f67f0a67d31684d-120081c32843f34e0c4b9f3479c2a667.r87.cf2.rackcdn.com/ssh-3.png)

8. Again, click **Save & Apply**.

   ![](http://1dac1f67f0a67d31684d-120081c32843f34e0c4b9f3479c2a667.r87.cf2.rackcdn.com/ssh-4.png)

