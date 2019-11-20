#### Authorization:
 VM (private key) -----scp-----> TPA (public key)

#### Encryption:
 VM (public key)  -----rsa-----> TPA (private key)


1. Create public and private keys for SCP(Copying with SSH) from VMs to TPA.
   1. public key for sending the packets from the VM to TPA
   2. private key for authorizing the packets in the TPA
2. Create a public and private keys for encryption.
   1. public key for encrypting the files that are to be send from the VM to TPA.
   2. private key for decrypting the files that are received from the VM.

