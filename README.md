# **Recovering an EC2 Instance After Losing an SSH Private Key**

Lost the original private key ```(server.pem)``` that had been in use for SSH into an EC2 instance. People on Stack Exchange were saying you were screwed if you lost it. Was not accepting that. 

Since AWS does not allow the original private keys to be downloaded once lost, I needed to create a replacement key and install its public key on the instance.

## Environment & Prerequisites

* **EC2 OS:** Ubuntu 22.04 / 24.04 LTS (includes EC2 Instance Connect by default)
* **Default SSH User:** `ubuntu` (`/home/ubuntu/.ssh/authorized_keys`)
* **Local Client:** Windows with WSL2 (Ubuntu)
* **IAM & Network:** `ec2-instance-connect:SendSSHPublicKey` permission and port 22 open to EC2 Instance Connect


### **1. Create a new EC2 key pair**
- From the AWS EC2 web console, create a new key pair.
- The new private key is downloaded to your computer.
You do not recover the old ```server.pem.``` This will be a completely new key pair.

### **2. Get into the EC2 instance**
- Use EC2 Instance Connect to open a terminal session to the running instance through the AWS Console.
- This will give shell access even though you no longer have the original SSH private key.

### **3. Get the public key from the new private key**
```ssh-keygen -y -f EC2.pem```

- This will take the new private key ```(EC2.pem)``` and output its corresponding public key.

### **4. Add the new public key to instance**

Open the SSH authorized-keys file:

```vi ~/.ssh/authorized_keys```

Add the newly generated public key, save it. Make sure to comment out the old key pair to invalidate it! At this point, the instance is configured to accept the new key pair.

### **5. Move the new private key to WSL2**

Move the new ```.pem``` private-key file through Windows and into your environment. If you are using WSL2, the file will have line endings that need to be converted: 

```dos2unix EC2.pem```

### **6. Fix the private-key permissions**

Restrict the private key so user can read it:

```chmod 400 EC2.pem```

### **7. Rename the replacement key**

Renam the new private key:

```EC2.pem``` → ```server.pem```

```server.pem``` was the filename you had previously used for the lost key. Renaming the file does not make it the old key. It is still the new private key. The filename itself has no cryptographic significance.

### **8. SSH into the instance**

You can then use:

```ssh -i server.pem ubuntu@EC2_INSTANCE```

and authenticate successfully.
________________________________________
```
The server has the public key

OLD server.pem (PRIVATE KEY) ← LOST
          │
          │ corresponding public key
          ▼
   authorized_keys
   
You can't recover the old private key.
Instead, create a replacement:

NEW PRIVATE KEY
      │
      │ ssh-keygen -y
      ▼
NEW PUBLIC KEY
      │
      ▼
~/.ssh/authorized_keys

Use the new private key from WSL2:

NEW PRIVATE KEY
      ↓
rename to server.pem
      ↓
dos2unix
      ↓
chmod 400
      ↓
SSH/SCP
      ↓
EC2 INSTANCE
```

The reason it works is that the new private key and the new public key are a matching cryptographic pair.
The server has the public key in ```authorized_keys```, while you possess the corresponding private key.


### Why Not Detach the EBS Volume?

AWS also has documentation for recovering access to an EC2 instance after losing its private key using a more involved process that requires stopping the instance, detaching/mounting its volume, modifying the SSH configuration, and then restoring the volume. I chose not to do this because I already had access through EC2 Instance Connect, and the instance was actively running a live service. I didn't want to stop the instance and drop active connections when I could simply add a new public key to ```authorized_keys``` and restore SSH access without taking the instance offline. What if you were running a production site? Taking the server down for that causes unnecessary downtime.
