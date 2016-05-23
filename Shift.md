## Shift Cipher
The program can encrypt, decrypt and auto decrypt using the shift cipher. 

#### Encryption
Shift cipher is a very simple cipher that encrypts the plain text by shifting each letter in the text by a given integer amount 1-26. For example, the letter A shifted by 3 is encrypted as D. The letter Z would be encrypted C because we wrap back to A.

Here is a longer example using a shift amount of 19.  

Plain Text:  
````Prepare the forces. We attack at midnight.  ````

Encrypted:  
````IKXITKXMAXYHKVXLPXTMMTVDTMFBWGBZAM  ````
 
#### Auto Decryption
Because the shift cipher is so simple, it can be easily cracked. One way to do it is to just shift by all 26 possibilities and look at the decrypted text. A human can easily determine if the decrypted is English.

The Classical Cipher program uses frequency analysis to determine what the decrypted text is. It does this by shifting the encrypted text by all 26 possibilities and comparing the shift to English. Each letter in the alphabet has a frequency of how often it is used. For example, in english the letter E has a frequency of 12.702 %. The Classical Cipher program also determines how many times each letter in the encrypted text is used. For example, if the letter G in the encrypted text has a frequency of 12.6 %, there is a good chance that in plain text the letter G is E. Therefore, you can shift your encrypted text down by 2. 

The shift auto decryption is extremely efficient. Here is an example of the output  

````Doing an automatic shift decryption...````  
````Frequency 19) 0.13021523512430297 Difference w/ English````  
````Frequency 8) 0.20735336800540133 Difference w/ English````  
````Frequency 4) 0.23433411626716413 Difference w/ English````  
````Frequency 15) 0.23839563344724415 Difference w/ English````  
````Frequency 23) 0.2476242560097049 Difference w/ English````  
````Frequency 6) 0.2528138267340006 Difference w/ English````  
````Frequency 5) 0.25345983865578925 Difference w/ English````  
````Frequency 12) 0.2546210710279467 Difference w/ English````  
````Frequency 21) 0.27341867559543154 Difference w/ English````  
````Frequency 20) 0.2793861050477844 Difference w/ English````  
````Frequency 10) 0.280091594975866 Difference w/ English````  
````Frequency 17) 0.28071045651997717 Difference w/ English````  
````Frequency 18) 0.2821797640214184 Difference w/ English````  
````Frequency 1) 0.2822360429304977 Difference w/ English````  
````Frequency 7) 0.2831474493028549 Difference w/ English````  
````Frequency 16) 0.2861480619204514 Difference w/ English````  
````Frequency 25) 0.28639566694821483 Difference w/ English````  
````Frequency 9) 0.2886471616508046 Difference w/ English````  
````Frequency 2) 0.29277999437382385 Difference w/ English````  
````Frequency 26) 0.2939840058468685 Difference w/ English````  
````Frequency 11) 0.3003549005460156 Difference w/ English````  
````Frequency 24) 0.3006309176298208 Difference w/ English````  
````Frequency 3) 0.301133361778672 Difference w/ English````  
````Frequency 22) 0.3022428052755441 Difference w/ English````  
````Frequency 14) 0.3058817655848433 Difference w/ English````  
````Frequency 13) 0.31779313719259705 Difference w/ English````  
````The best choice to shift is: 19````  
````Doing a shift decryption...````  
````Shift decryption complete!````  
````PREPARETHEFORCESWEATTACKATMIDNIGHT````  
