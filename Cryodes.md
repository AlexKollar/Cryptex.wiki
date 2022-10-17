## **_THE USE OF THE SOFTWARE IN THIS SECTION IS DANGEROUS. PROVIDED FOR EDUCATIONAL PURPOSES._**
### **_THE SSG AND ANY PARTIES THERE IN DO NOT HOLD RESPONSIBILITY FOR THE MISUSE OF THIS SOFTWARE._**
 
## Before use.  
Understand that Cryodes are setup in a way that it will not _inherently_ biff your system. As of initial writing Cryodes have not been fully implemented into Cryptex as we are doing a full patch on the topic we are calling '**devnull**' which will focus on the development of Cryptographic malware, PoC obfuscation and system mining programmes.
   
How we achieve safety is by containing each cryode in its own directory and the code is designed to inherently avoid interaction with any file outside of the specified directory. That isn't to say, the code cannot be modified once on your machine to interact in a way in which you feel is appropriate the ideals of a PoC is to act as a building block for you - the learner, to adapt to code to your needs as you learn and grow to understand it.
***
# Cryode 1 - Loki
Loki is a simple ransomware which encrypts files in its directory using fernet and creates a key for later decryption, _do not remove this key_.
  Future functions of Loki will have you able to specify a given file _or_ directory and it can assist in encryption/decryption of the given file or sub-directories of a specific directory location.  As well as this the foundation for RSA-4096 pub/priv key generation on-request has already been setup too.

Any file/s inside the loki directory (_besides the loki.py and fernet key_) will be encrypted/decrypted when you run loki.
  As such you can treat is as a 'vault' of sorts or place the loki.py into any directory in which you which to encrypt the content files (for safety purposes loki.py doesn't inherently encrypt subdirectories of any directory it's placed into) just remember not to remove the produced key for the given directory until you've unencrypted the files or you may never gain access back.  Loki by the nature of fernet, will not recycle keys and will always generate new ones.
### Pre-Implimentation instructions: 
1. Navigate to the loki directory in Cryptex
```
cd ~/git/Cryptex/cryodes/loki
```
2. Make a test file
```
touch example.txt && echo "This is some text" > example.txt
```
3. Encrypt
```
python3 loki.py -encrypt
```
> You will notice that it generates a fernet.key - **DO NOT LOSE THIS, AS YOU WILL NOT BE ABLE TO DECRYPT DATA WITHOUT IT.**
> It'll generate a new key for each directory you run the loki.py in, do not remove the directories key unless you've decrypted the data in that directory first.
4. Decrypt
```
python3 loki.py -decrypt
```