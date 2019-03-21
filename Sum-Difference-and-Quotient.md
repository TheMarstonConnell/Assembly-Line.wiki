Use Machine Language for this example:

01000	#inputs into 0  
01001	#inputs into 1  
03000	#sends 0 to AC  
07001	#adds 1 to 0  
04002	#puts sum into 2  
03000	#sends 0 to AC  
08001	#subtracts 1 from AC  
04003	#sends difference into 3   
05000	#sends 0 to MQ  
10001	#divides MQ by 1  
06004	#sends MQ to 4  
02002	#outputs sum  
02003	#outputs difference  
02004	#outputs quotient  