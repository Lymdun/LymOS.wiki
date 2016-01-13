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
This file is what I call a brain, or the principal core. It's divided into two parts, separated by an equal sign (=). Before the equal sign, the piece of sentence to which the program should respond. After the equal sign, the answer that the program has to give.
For example "hello = Hi my friend!" means that if the program receives "hello", he will answer "hello my friend" and stop.
It's that simple. No quotes, no tags, just to put an equal sign and a line jump.  
  
Of course, one can happily save variables, add conditions, reuse phrases scraps etc.
LymOS use more cores: AR.txt, insultee.txt (when insulted) and aidemod.txt (to help change it). One can imagine the brain changing chatterbot by language, age or gender of the interlocutor ...
You can change your core with the "chgcerva".  

