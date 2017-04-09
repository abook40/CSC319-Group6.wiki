# API for Sendimentary Analysis
### Table of Contents  
[Class: HashTable](#hashtable)

[Class: WordEntry](#wordentry)
    
<a name="headers"/>


***

## HashTable

#### Constructor for HashTable

Creates an array of ``WordEntry`` Objects

e.g.
``WordEntry arr[] = new WordEntry[4];``

<a href="#top">Back to Top</a>

#### computeHash | Type: GET

Takes a word and turns it into an int to be used for the ``HashTable`` array index, by Hash function

INPUT: (String) to be converted to an index value

OUTPUT: (int) index value of the array

e.g. "Hello" -**returns**-> 1

<a href="#top">Back to Top</a>

#### put | Type: PUT

First, look to see if word already exists in hash table via ``contains``
* If true: ``addNewAppearence`` with the score to the ``WordEntry``
* Else: instantiate new ``WordEntry`` for the word and push it on the list at the appropriate array index

INPUT: (String, int) Word and score to be inserted to ``HashTable``

OUTPUT: (void)

e.g. "Hello" 1 -**inserted**-**into**-> ``HashTable[1]``

<a href="#top">Back to Top</a>

#### contains | Type: GET

Uses ``computeHash`` on the word, if array index is empty, return false, else return true

INPUT: (String) Word we think is inside ``HashTable``

OUTPUT: (boolean) Whether it is inside or not

e.g. "Hello" -**returns**-> false

<a href="#top">Back to Top</a>

#### getAverage | Type: GET

Use ``computeHash`` on word to access index of it:
* If empty: return ``2.0``
* Else: then use ``getAverage`` method of that ``WordEntry`` object in that array index. 

INPUT: (String)

OUTPUT: (double)

e.g. "Hello" -**returns**-> 3.0

<a href="#top">Back to Top</a>

***

## WordEntry

#### Constructor of WordEntry

Creates new ``WordEntry`` Object of ``String`` and ``int``

e.g.

``WordEntry byebye = new WordEntry("ByeBye", 2);``

#### addNewAppearance | Type: PUT

Method takes a new score for a word that is already in HashTable and increases the score in HashTable by the new score. Also numAppearances +1

INPUT: (int) The score for our word

OUTPUT: (void)

e.g. 

``WordEntry byebye = new WordEntry("ByeBye", 2); //instantiate WordEntry object byebye``

``byebye.addNewAppearance(6); //call method``

``//"byebye" score is now 8, because 2 + 6``


<a href="#top">Back to Top</a>

#### getWord | Type: GET

Gets the word

INPUT:

OUTPUT: (String) The word of this ``WordEntry`` Object

e.g.

``byebye.getWord();`` -**returns**-> "ByeBye" 

<a href="#top">Back to Top</a>

#### getAverage | Type: GET

Gets average via ``totalScore``/``numAppearances``

INPUT: 

OUTPUT: (double) The average score of the word

``byebye.getAverage()`` -**returns**-> ``2.0``

<a href="#top">Back to Top</a>

***
