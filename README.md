Recovering an EC2 Instance After Losing the SSH Private Key
I lost the original private key (server.pem) that I had been using to SSH into my EC2 instance. People on Stack Exchange were saying you were screwed if you lost it. I was not accepting that. 
Since AWS does not allow the original private keys to be downloaded again, I needed to create a replacement key and install its public key on the instance.
1. Create a new EC2 key pair
•	From the AWS EC2 web console, I created a new key pair.
•	The new private key was downloaded to my computer.
I did not recover the old server.pem. This was a completely new key pair.
2. Get into the EC2 instance
•	I used EC2 Instance Connect to open a terminal session to the running instance through the AWS Console.
•	This gave me shell access even though I no longer had my original SSH private key.
3. Get the public key from the new private key
I used:
ssh-keygen -y -f EC2.pem
This took the new private key (EC2.pem) and output its corresponding public key.
The important distinction:
EC2.pem       = PRIVATE KEY
output        = PUBLIC KEY

4. Add the new public key to the instance
I opened the SSH authorized-keys file:
vi ~/.ssh/authorized_keys
and added the newly generated public key, saved it. 
authorized_keys contains the public keys that are allowed to authenticate to that account.
At this point, the instance was configured to accept the new key pair.
5. Move the new private key to WSL2
I moved the new .pem private-key file through Windows and into my WSL2 environment.
Because the file had passed through Windows, I converted its line endings:
dos2unix EC2.pem

6. Fix the private-key permissions
I restricted the private key so that only my user could read it:
chmod 400 EC2.pem

7. Rename the replacement key
I renamed the new private key:
EC2.pem → server.pem
I did this because server.pem was the filename I had previously used for the lost key.
Renaming the file did not make it the old key. It was still the new private key.
The filename itself has no cryptographic significance.
8. SSH into the instance
I could then use:
ssh -i server.pem user@EC2_INSTANCE
and authenticate successfully.
SCP also worked using the same private key.
________________________________________
The original setup was:
OLD server.pem (PRIVATE KEY) ← LOST
          │
          │ corresponding public key
          ▼
   authorized_keys
I couldn't recover the old private key.
Instead, I created a replacement:
NEW PRIVATE KEY
      │
      │ ssh-keygen -y
      ▼
NEW PUBLIC KEY
      │
      ▼
~/.ssh/authorized_keys
Then I used the new private key from WSL2:
NEW PRIVATE KEY
      ↓
renamed to server.pem
      ↓
dos2unix
      ↓
chmod 400
      ↓
SSH/SCP
      ↓
EC2 INSTANCE
The reason it worked is that the new private key and the new public key were a matching cryptographic pair.
The server had the public key in authorized_keys, while I possessed the corresponding private key.

Side Note:

I did not recover the lost key. I replaced it.
AWS also has documentation for recovering access to an EC2 instance after losing its private key using a more involved process that requires stopping the instance, detaching/mounting its volume, modifying the SSH configuration, and then restoring the volume. I chose not to do this because I already had access through EC2 Instance Connect, and the instance was actively running a live service. I didn't want to stop the instance and drop active connections when I could simply add a new public key to authorized_keys and restore SSH access without taking the instance offline. What if you were running a production site? Taking the server down for that causes unnecessary downtime.
