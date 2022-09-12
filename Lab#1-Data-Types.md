Lorena Castillo                                                            Sept.10th 
Lab #1 Data types:  Castillo_lab1.docx

The purpose of the lab is to make sure you can define terms learned during week 2 lessons. Not only because we are in class but helps us understand the basics of being able to understand how the translation from all types of  

Defining Terms * 
   The following first two coding methods are part of the alphanumeric code. As followed ASCII & EBCDIC. 

## ASCII = ##
 The American Standard code information interchange is a way to use characters from letters to symbols and even numbers. It's made up of 7 bits that make 128 characters.   
ASCII has a chart that represents what each character defines; for example, if we look at  “ %,” this is translated in decimals as 37 and Hexa as 25. This makes the job easy, similar to hexadecimal, except that they have 16 bases.  They are comprised of  A to Z upper and lower case, special characters, # 0-9  &  control  . Understanding what this means is that human communication and devices communicate are very different, with one mission being for it to be able to work alone. Computers only know ones and zeros, and we humans communicate so easily through images, signs, worse, etc. This is very similar to using Morse code, another way to communicate its case sensitive, just like another way to communicate. 


## EBCDIC- ##
 Aka, also called “Extended Binary Coded  Decimal Interchange Code” is made up of  8-bits that are 256 characters long. As we can look at the difference between ASCII & EBCDIC bits #, by only one, the # of characters rises and multiplied 2x’s. 
    

## Decimal -  ##
The decimal system works with the 10-base system. When we were children, we would work with a base of 10. The bases # starts from 0 to 9,  It’s quite simple all you have is from 0-9     
          Ex .  turn 75 to Binary 



  9           8       7         6       5         4           3         2        1
   256   128   64        32    16          8         4          2       1 

 0         0       1           0       0            1         0          1        1= 75  

##Binary ##
 Base 2 is used as well as only remembering there are only 2 digits weather  helps determine with the help of bits  if it’s “off or on.” 
  256   128   64        32    16          8         4          2       1   
2^9    2^8  2^7   2^6  2^5      2^4    2^3     2^2     2^1 
##Hexadecimal## 
 Just remember that this conversion has a base of 16 . For example 

     16^0 = 16     16 ^1= 16      16 ^ 2= 256 

I.	Convert ASCII “ Hello,friend! ”  -->(Decimal) 
 Hello , friend !
72,   101   ,108 ,    108 ,   111,   44 ,  32 ,   102,    114,   105,   101,    110,   100 ,    31 
    H     e         l          l        o     (,)      (space )      f      r        i        e        n        d        1 


II.	Convert EBCDIC “ Hello, friend! ”  -->(Hexadecimal)
   Hello ,  friend ! 
200  133  147  147  150  107  64      134  153  137  133  149  132  79 
H       e       l       l     o    (,)    {space}    f     r     i     e      n      d     ! 


III.	Convert  “ This class is great!”  from hexadecimals -> ASCII 
This     {space }      class     {space}  is    {space}        great !
54  68  69 73  {20}  63 6C  61  73  73 {20} 69 73 {20}  67 72 65 61 74 21 


IV.	Convert (hexa)  “ ff ” from binary to decimals 
    FF =>  Binary Base 2 1110 1110 => Decimal 15 , 15  


V.	Convert network 255.255.128  (hexa) 
A.	Subnet /17 
B.	Netmask 255.255.128 
C.	Hexadecimal “ 0x” ffff 8000 
D.	Binary 
11111111    11111111   10000000
255              255            128    {2^7)


                                Off,Off , 2, Off , = 2         8+ 4+Off + 1 = 13 


VI.	Convert Binary #   0   0   1   0              1101    to dec -> hexa
➔	                    0010 (two hexadecimal) ( two decimal place ) 
➔	                   1101  ( D  hexadecimal ) ( 13 Decimal ) 



