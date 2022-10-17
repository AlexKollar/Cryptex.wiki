## **_THE USE OF THE SOFTWARE IN THIS SECTION IS DANGEROUS. WE PROVIDE IT FOR EDUCATIONAL PURPOSES ONLY. THE SSG AND ANY PARTIES THERE IN DO NOT HOLD RESPONSIBILITY FOR THE MISUSE OF THIS SOFTWARE._**  
  
### Now for the why... In order to properly combat these kinds things we need to have an understanding of how they work. So that is why.  
***
 
## Before use.  
Understand that Cryodes are setup in a way that it will not inherently biff your system. As of initial writing Cryodes have not been fully implemented into Cryptex as we are doing a full patch on the topic we are calling **devnull** which will focus on the development of Cryptographic malware.  
   
How we achieve safety is by containing each cryode in its own directory. By default each cryode is developed in a way that it will only interact with items in its containing directory.
***
# Cryode 1 - Loki
Loki is a simple enough ransomware. It encrypts files in its directory using fernet.  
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
> You will notice that it generates a fernet.key. **DO NOT LOSE THIS AS YOU WILL NOT BE ABLE TO DECRYPT DATA WITHOUT IT.**
4. Decrypt
```
python3 loki.py -decrypt
```