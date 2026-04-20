## Files in this Repo

- [acitivy3.txt](acitivy3.txt)
- [create-lamp-instance-fixed.sh](create-lamp-instance-fixed.sh)
- [create-lamp-instance-userdata.txt](create-lamp-instance-userdata.txt)
- [create-lamp-instance.sh](create-lamp-instance.sh)
- [image-1.png](image-1.png)
- [image-2.png](image-2.png)
- [image.png](image.png)
- [instructions.md](instructions.md)
- [README.md](README.md)
- [script_output.txt](script_output.txt)

# Activity 3 Instructions

## 1. Connect to the CLI instance

After running the lab, use the `.pem` file to connect to the CLI instance.

## 2. Configure AWS credentials

Run the following command and enter your `accessKey`, `secretKey`, and `region` when prompted:

```bash
aws configure
```

## 3. Back up the script

Change to the scripts directory and create a backup of the script:

```bash
cd ~/sysops-activity-files/starters
cp create-lamp-instance.sh create-lamp-instance.backup
```

## 4. Open the script

Open `create-lamp-instance.sh` in the editor:

```bash
vi create-lamp-instance.sh
```

## 5. Review the script in your IDE

For easier analysis, copy the script into your IDE so it is easier to read.

## 6. Compare the original script with the notes

There are some issues in `create-lamp-instance.sh`. I documented my observations as comments in that file and also extracted some commands to run separately in `activity3.txt`. If anything is still unclear, read `activity3.txt` and compare it side by side with `create-lamp-instance.sh` and read the comments.

## 7. Review the fixed script

Open `create-lamp-instance-fixed.sh`. I made the following changes and included comparison screenshots showing the fixed version on the left and the original on the right:

- Removed filter arguments: ![alt text](image.png)
- Fixed the port number in the security group: ![alt text](image-1.png)
- Removed the hard-coded region and used the `$region` variable: ![alt text](image-2.png)

## 8. Copy the fixed script

Open `create-lamp-instance-fixed.sh` and copy all of its contents.

## 9. Paste the fixed code into the original script

Paste the code into `create-lamp-instance.sh` in the SSH window.

Tips:

- To open the text editor, run `vi create-lamp-instance.sh`
- To delete the previous code, run `:%d`
- To paste the fixed script, type `i` and paste it
- To save the file, press `Esc` and type `:wq`

## 10. Re-run the script

Run the script again:

```bash
./create-lamp-instance.sh
```

Wait about 5 to 10 minutes because the instance need some time to bootup and user data needs time to create the database and unzip the website source code. If you followed the steps correctly, you should be able to open the website.

Use this link:

```text
http://<public-ip>/mompopcafe/
```

Sometimes the browser adds an `s` after `http` to make it secure, but that prevents the website from loading.

## 11. Note about the new instance

The newly created instance does not have a key pair, so it cannot be connected to using SSH with the provided `.pem` file.

## 12. Troubleshoot the web server

To troubleshoot the web server, go to the EC2 console and choose the London region, then go to Instances, select `mpnPopCafeServer`, click Connect, and on the EC2 instance connect tab click Connect.

In that window, you can install `nmap`, which is a port scanning tool:

```bash
sudo yum install -y nmap
nmap -Pn <public-ip>
```

You can also check whether the user data ran successfully with this command:

```bash
sudo tail -f /var/log/cloud-init-output.log
```
