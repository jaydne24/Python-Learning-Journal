# Python-Learning-Journal
My progress self-teaching myself python! I want to keep track of my journey so I can see my progress and maybe share it with others who felt similarly scared to start like me. I originally wanted to learn because of some daily-life problems that I wanted to fix myself, and a lot of it pointed to needing to learn coding. I did some research, learned python was both the best for beginners and the best-fit for automation of daily tasks like I wanted, and now it is something fun and I look forward to doing.

RECENT ENTRIES  
---
* Day 7 | 1/1/2027 - Functions and Scope + Kitchen Inventory Tracker + Apply Discount Function - 80 Minutes  
-Lesson for Functions and Scope (1.5 pgs)  
&nbsp;&nbsp;-Functions, def(), parameters & arguments, return, global/local scope  
-Did the "Kitchen Inventory Tracker" Workshop: Used functions, math oprations, and if statements  
&nbsp;&nbsp;-One function calculated and printed total number of items and printed how much of each type, one function determined if there were enough eggs to be used, and the third function used that used eggs function to determine if you could make a fried egg which was then used to update the first function's inventory  
-Did the "Apply Discount Function" Lab: Used local variables, isinstance, and math in indented if/elif/else to give returns  
&nbsp;&nbsp;-Checked if the variables (price, discount) were valid numbers, and if so calculated cost  
&nbsp;&nbsp;&nbsp;&nbsp;-This one really took me time. My first struggles came in how to determine if the variables were numbers and send beck a message. I went back in my notes and determined I could use isinstance to return T/F, and if it was == to False then it'd return the failure message. It worked, but then I tried to use else for if they were numbers but it wasn't specific enough so for simplicty I also specified they both had to be numbers. My biggest struggle was getting proper results (it kept saying error or none whenever I intentionally put non-numbers), and when thinking I realized print naturally returned none for functions. So, I moved the print outside of the function and replaced it with return so I could print the given value instead of the function printing itself. A lot of mistakes and struggle, but I figured it out without searching and felt accomplished! Excerpt below:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;elif isinstance(discount, (float, int)) == False:  #  If the discount is not a number (there's one for price above it)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return 'The price should be a number'  #  Say the price should be one (this is within function apply_discount, so return works)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;elif isinstance(price, (float, int)) and isinstance(discount, (float, int)):  #  If both discount and price are numbers  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if price <= 0:  #  If price is 0/negative  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return 'The price should be greater than 0'  #  Say it should be positive, no such thing as negative price  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;elif discount < 0 or discount > 100:  #  If discounnt is negative or more than 100  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return 'The discount should be between 0 and 100'  #  Say it should be between, can't be negative or more than 100% off  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return price - (price * (discount * .01))  #  If parameters don't fulfill previous conditions, calculate price  
  
* Day 6 | 12/31/2026 - Booleans and Conditionals + Movie Ticket Booking Calculator + Travel Weather Planner - 100 Minutes  
-Lesson for Booleans and Conditionals (1.5 pgs)  
&nbsp;&nbsp;-Conditional statements and comparison operators, truthy/falsy values, boolean operators (and/or/not), short-circuiting, identity operators (is/isnot)  
&nbsp;&nbsp;&nbsp;&nbsp;Familiar from VEX coding! Is a bit confusing with weirdly worded and complex explanations (especially w/ things like != and is not), but I found it easier to translate these to normal logical sentences based on what I needed. Made it feel real world and understandable.  
-Did the "Movie Ticket Booking Calculator" Workshop: Uses variables in if/elif/else statements  
&nbsp;&nbsp;-Checked the various conditions (e.g. age, time) to determine eligibility to purchase a ticket as well as the final price after extra charges and discounts determined by the conditions  
&nbsp;&nbsp;&nbsp;&nbsp;-Starting to feel complex, and its getting more fun because of that. Feels like a puzzle! Still doesn't feel too complicated, and again seeing something that could easily be useful in real life.  
-Did the "Travel Weather Plan" Lab: Create variables and assign your own values, use in if/elif/else statements  
&nbsp;&nbsp;-Checked 5 variables (is raining, distance to travel, have bike, have car, have app) w/ nested statements to determine if travel was possible. No steps given, only instructions on what to achieve  
&nbsp;&nbsp;&nbsp;&nbsp;-The many nested statements and zero steps made this a lot more complicated, but I enjoyed it so much more. It took me some reading and thinking, but I was able to figure it out without any major stepbacks or errors. Since labs are complex tests and unguided, I'll give excerpts of code I wrote with some added comments:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;elif distance_mi > 1 and distance_mi <= 6:  #  If distance  to travel is more than 1 and less than 6 miles:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if has_bike == True and is_raining != True:   #  If you have a bike and it is not raining:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;print('True')  #  Travel is possible  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;else:  #  If you don't have a bike or it is raining:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;print('False')  #  Travel is not possible
  
* Day 5 | 12/26/2026 - Numbers and Mathematical Operations + Bill Splitter - 45 Minutes  
-Lesson for Integers and Floats (1.5 pgs)  
&nbsp;&nbsp;-Definitions review, functions (**, //, %, abs(), round(), etc.). Augmented Assignment w/ numbers, and f strings for displaying values (f"{value:.xf}")  
-Did the "Build a Bill Splitter" workshop: Used 6 variables (str and floats) and performed various calculations
&nbsp;&nbsp;-Used augmented assignment for running total, f strings to get 2 decimal prices, rounding to get actual cash values, and standard multiplication for tips
&nbsp;&nbsp;&nbsp;&nbsp;-Relatively simple, but it was great seeing a very clear every day usage case for coding.
  
* Day 4 | 12/26/2026 - Employee Profile Generator + Validator Coding - 100 Minutes
-Did the "Employee Profile Generator" workshop: Made and printed 15 variables covering basic info such as address and names  
&nbsp;&nbsp;-Made with concatenation (e.g. first + last = full name), slicing, and interpolation (f strings)  
&nbsp;&nbsp;&nbsp;&nbsp;-Again, easy to understand but made so many mistakes. Many times I forgot quotes for strings, and accidentally included them on variables that are supposed to be integers. Again, just need to make it a habit. Being told the error and figuring it out by reading the error and looking closely at the instruction just made it more satisfying to finish.  
-Did the "Employee Profile Validator" workshop: Made and printed 27 variables covering things like email, address, and phone number  
&nbsp;&nbsp;-Made using same skills as last time, but now with methods (e.g. .title,. strip, .split, .join, .find) taught during the workshop  
&nbsp;&nbsp;&nbsp;&nbsp;-Even MORE things to know. Memorizing is going to be a new challenge. But, I'm already developing good habits! I'm much more consistently naming variables and using f strings, and hardly had to go back to fix things other than typos (which is a struggle in of itself, but more my typing ability than coding...)  
  
* Day 3 | 12/23/2026 - Report Card Coding + Strings Intro - 45 Minutes  
-Did the "Build a Report Card Printer" workshop: created variables name (str), is_student (bool), age (int), score (float).   
&nbsp;&nbsp;-Printed the variables, their types, and isinstance checks.    
&nbsp;&nbsp;&nbsp;&nbsp;-Easy to understand, but struggled with specific details like using '' for ONLY the strings. Just need to make it a consistent habit through experience!  
-Introduction Lesson for Strings (4 pgs)   
&nbsp;&nbsp;-Multilines, quotation marks, in, len(), indexing, immutability, concatenation & interpolation, slicing & indexing  
&nbsp;&nbsp;&nbsp;&nbsp;-LOTS of new info. Everything is making sense still, although I'm a bit confused on the use of / when using quotation marks in a string. Looks like it has one before the quotes and one before the end quote which seems a bit weird. Searched it up and it makes much more sense. The / applies to the character after it rather than working like () or "". 

* Day 2 | 12/22/2026 - Journal + Variables - 45 Minutes  
-Set this whole journal up and wrote data entry for the 20th  
&nbsp;&nbsp;~Such strange formatting? Bit confused, had to go back and search up how to indent and create new bars. Looks way better now!  
-Began learning basics of Variables on freeCodeCamp (2 pgs)  
&nbsp;&nbsp;-Variable naming rules and conventions, data types, comments, and print/type/isinstance function  
&nbsp;&nbsp;&nbsp;&nbsp;-Started keeping notes in a paper notebook. 2 pages already! I understand it pretty well and I'm excited for the workshop that's next (it's way too late and I can't do it today...). I recognized the comments thing from VEX coding in one of my classes, which is cool. 

* Day 1 | 12/20/2026 - Preparation - 60 Minutes  
-Spent all day researching programs and apps  
&nbsp;&nbsp;-For learning: freeCodeCamp, Harvard's CS50's Introduction to Programming with Python as backup option  
&nbsp;&nbsp;-Absolutely struggled to download the Python installer, 3.1.5, and VS Coding  
&nbsp;&nbsp;&nbsp;&nbsp;-Couldn't connect VS and Python for 30 minutes, took a 5 minute break, came back, and searched through my downloads to ensure I had everything and found that the python itself (not the installer) failed to download. Got it working! (rough start, but all good)
