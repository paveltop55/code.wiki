<strong><em>while </em></strong>turns > 0:
   wrong = 0
 
   <strong><em>for </em></strong>char <strong><em>in </em></strong>word:
       <strong><em>if </em></strong>char <strong><em>in </em></strong>guesses:
           print(char, end=" ")
       <strong><em>else</em></strong>:
           print("_", end=" ")
           wrong += 1
 
   print("\n")