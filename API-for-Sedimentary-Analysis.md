# API for Sendimentary Analysis
#### Table of Contents  
[Class: HashTable](#hashtable)
*bla

[Class: WordEntry](#wordentry)
* [addNewAppearance](#addnewappearance)
* [getWord](#getword)
    
<a name="headers"/>

## HashTable
#### computeHash | Type: GET

Takes a word and turns it into an int to be used for the ``HashTable`` array, by Hash function

#### put | Type: PUT

Checks word via ``computeHash``:
1.  If the word is already in the array:
* Use ``WordEntry`` method ``addNewAppearance`` with the new score to the already existing ``wordEntry`` class of the word
2.  Else:
* Create a new Entry containing the word and score and push it into array with the computed hash

#### contains | Type: GET

Uses ``computeHash`` on the word, if array index is empty, return false, else return true

#### getAverage | Type: GET

Finds the word in the ``HashTable`` via ``contains``: 
* If false: return ``2.0`` 
* Else: use ``computeHash`` on word to access index of it, then use ``getAverage`` method of that ``WordEntry`` object in that array index. 

***

## WordEntry
### addNewAppearance 

Method takes a new score for a word that is already in HashTable and increases the score in HashTable by the new score. numAppearances should also +1

* Method Type: ****PUT****

### getWord

Gets the word 



***
