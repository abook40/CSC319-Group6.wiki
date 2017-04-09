# Welcome to the CSC319-Group6 wiki!

_Github wiki for the project "Movie Review: Sentiment Analysis". Group 6._

## Project Description   

Program assigned is used to predict how positive any random review is by looking at previous reviews and their scores. 

How it does this is by:

1. Reading a file full of scores and comments following the following format.
          
        File Format: (Number: 0 to 4) {space: " "} (Comment) (New line) etc.

2. Assigning words into a WordEntry object 

   > Where each WordEntry object contains:
   > * The word
   > * Score of how positive a word is
   > * Number of occurences

3. Storing WordEntry objects into HashTable.

4. Using the main class, program will now predict whether input is a positive statement or a negative statement

Sample outputs: 

       enter a review -- Press return to exit:
       A weak script that ends with a quick and boring finale
       The review has an average value of 1.79128
       Negative Sentiment
  
       enter a review -- Press return to exit:
       Loved every minute of it
       The review has an average value of 2.39219
       Positive Sentiment

Description of method functions in this link: [API Documentation](https://github.com/abook40/CSC319-Group6/wiki/API-for-Sedimentary-Analysis)

#### Reports:

[First week of Weekly Backlog Report](https://github.com/abook40/CSC319-Group6/wiki/Weekly-Backlog-Report-1)

[First week of Weekly Report](https://github.com/abook40/CSC319-Group6/wiki/Weekly-Report-1)