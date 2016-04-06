Welcome to the @larry_timmins security-errata wiki! 
Please note:  

# April 2016
## Blue Team Handbook:Incident Response Edition Version 2.0 (placeholder)
## Author: Don Murdoch, GSE, MBA, CISSP + 14


### 3. Six Steps of Incident Response
* Table 1 Step One: Preparation "Jump bag contents"; located on 2nd row on Page 7, 4th sentence
     "Common <B>and</B> tools (and a Leatherman!)"
* Remove first "and" so 4th sentence reads "Common tools (and a Leatherman!)"


### 11. Secure Communications, top of page 40
* "<B>Generate private key</B>" isn't immediately followed by solution (like rest of examples on page).
* Move <I>gpg --gen-key <<< will prompt you for establishment information</I> up 3 lines to just below "<B>Generate private key</B>" and just before <I>List keys:    gpg  --list-keys</I>


### 37. Password Assessment
* 2nd Paragraph, Page 119 reads
     "... Ideally, you would want the percentage of "easy to guess" passwords to decrease, the time required to crack elevated accounts to <B>decrease</B> and become computationally non feasible."
* I think "the time required to crack elevated accounts to <B>increase</B> and become computationally non feasible" is the correct progressive measure of improved password complexity.