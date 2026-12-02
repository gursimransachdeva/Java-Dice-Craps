# Java-Dice-Craps
This is a Mastery Check for Unit 2 FRQ

**VIDEO**
https://drive.google.com/file/d/18qzuplvhjV4zTk-LpNN5LfyySzHXAcUt/view?usp=sharing 

**Day 1:**
First, I did my research on what Dice Craps was and how to play it in order to understand the given algorithm of the starter file. Then I finished the TODO 1 on the starter file which made me create the scanner object and renaming it to input. 

**Day 2:**
I finished the code for java dice craps with all the requirements listed and debugged them. Fortunately, the code works and now I moved onto the requirements I need to add for the mastery check.

**Day 3:** 
I finished the complete code by adding the betting amount to the game so the game can be a 1 on 1, player vs. computer. Then I started working on the mastery check portion of the code, so I included a feature where the player gets to input their name and the amount they would like to be into their name. I made it two digit, so it can be easier to use later on. Then, I used substring to extract the username and parseint() to get the number inside the given username. 

**Mastery Check Requirements Fullfilled**
- Scanner Creation (created on line 5) - Day 1
- indexOf syntax (created on line 11) - Day 1
- substrings & casting (created on lines 10 and 41) - Day 2
- return concat string (line 23) - Day 3

**DEBUGGED ALL ON DAY 3**

**QUESTIONS**

**How do you play Craps?:**
The Roller: Everyone rolls two dice. The highest roll becomes the "Roller". Ties re-roll until a winner is decided. The Bets: The Roller sets the bet amount. All other players must collectively match that bet. The Come Out Roll: Roller bets on "Pass" (aiming for 7 or 11). Others bet on "Crap" (aiming for 2, 3, or 12).
The Point: If the first roll is NOT a 7, 11, 2, 3, or 12, the rolled number becomes "The Point". Rolling for the Point: Pass bets now win if the Roller hits the Point before rolling a 7. Crap bets (7 Out) now win if the Roller hits a 7 before the Point. The Payout: Winner takes the pot (doubling their money). If the crowd wins, they split the Roller's money. 

**When does a player win?**
The player wins when they roll a 7 (before the point number) or an 11 or if you roll out the point number, which is the initial roll that they put. 

**What code components are necessary to build the game?**
The code components that were necessary to build the game are having a while loop to keep the game running until the player wins or loses. The code also needs to have a feature using math random to replicate the rolling of the dice. Lastly, we need a variable that holds all the betting money.

**Where does DeMorgan's law apply to the logic?**
DeMorgan's law applies to the logic especially in the while loop since we need to check if the role is !(roll == 7 || roll == 11). This is because this is an automatic win and the code loops until the roll is either the point or 7/11.

**Create a truth table based on the game logic.**
https://docs.google.com/spreadsheets/d/1-FASB0IfzpaAcEi_E-f5LUx9-XA2Q1MeKA0mDsTDWlI/edit?usp=sharing 
