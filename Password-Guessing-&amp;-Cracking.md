## Password Guessing
### CEWL 
> Objective: Use CEWL to create a custom wordlist for the shire bio pages of Frodo, Pippin, Bilbo, and Samwise from http://10.0.5.21. 

1. To get all of the words off of the target site I used the command: 
    - ```cewl -d 1 -m 3 -w samwise.big.txt http://10.0.5.21/bios/samwise```
        - ```-d```: 
        - ```-m```: 
        - ```-w```: 

2. From the large list of words from the website, we were told that the password is most likely a proper noun, so I grepped for any word that was uppercase using: 
    - ```grep -Po "[A-Z]+\w*" samwise.big.txt >> samwise.small.txt```
3. Finally, I went into the file using vi and removed anything that wasn't a proper noun, such as words like the, and, is, from, etc. 

### Rsmangler 


### Dirb 

## Password Cracking 

### Hydra 

### Medusa? 