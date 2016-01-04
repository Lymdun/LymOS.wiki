Welcome to the LymOS wiki!   
   
   
   
I - Files  
II - Basic Tools  
III - Logs, variables and conditions  
IV - Feature List  
  
  
# I - Files
  
The AI system operates in several parts, treated one after the other.  
  
### 1) Index.php #
This is the program that will receive the sentence of the user and respond, by digging information in other files, reading line by line from top to bottom.  

### 2) Correction.txt #
After receiving the sentence, index.php will correct any mistakes of the user with this file. Correction.txt the file is parsed line by line. If a word in the phrase of the user corresponds to what is written before the equal sign, it is replaced by what comes after.
For example, the line "thiis = this is" transform the phrase "thiis certain" in "this is certain"
This file is extremely convenient. It can be used to correct mistakes, but also to use synonyms or change gramaticales structures.
For example "they call me = my name is".  

### 3) AR.txt #