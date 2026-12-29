# loss-reserving
# Loss Reserving Chain Ladder vs  Bornhuetter-Ferguson

# Question
At the end of 2007, how much should IMT Ins Co Mut ,the company in question set aside for unpaid auto claims?

# Data
CAS "Loss Reserving Data Pulled from NAIC Schedule P", private passenger auto,
accident years 1998-2007, in thousands of dollars. I chose IMT because it had
complete data and positive premium in every year.

#  Method
 Chain ladder on paid losses, weighted-average factors, no tail
Bornhuetter-Ferguson, expected loss ratio 0.643 (average of 1998-2002)

#  Results
 Method  Reserve  Error 

 Chain ladder  15,129  -7.6% 
 Bornhuetter-Ferguson  17,199  +5.0% 
 Actually paid (through age 10)  16,378 

![Claim development](report/development.png)

B-F was closer on the total, but chain ladder had smaller year-by-year errors.
B-F helped most for 2007 and hurt for 2006.

# Limitations
One company, one point in time, and no payments assumed after year 10.

# Next steps
Test more companies and compare paid with incurred losses.