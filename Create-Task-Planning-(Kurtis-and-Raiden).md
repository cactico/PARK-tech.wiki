# PLAN!

## Idea: Hangman. We will provide two options of gameplay: A hangman for book titles and another for famous authors.
### PBL Plan
Although we plan on creating the final product in python solely as a repeating loop of the game, we plan to develop one based in html and javascript first, and then considering changing the style of it depending on what seems more optimal to explain.

## Create Task Requirements:
- [x] **Instructions for input:** To answer this, we will use user-generated inputs.
- [x] **Use of at least 1 list:** We will use either 1 or 2 lists to store the titles or authors for books
- [x] **At least 1 procedure:** We will use two procedures/functions to make our code work. One will be the function that runs the game for the titles, while the other will be for the authors.
- [x] **An algorithm that includes sequencing, selection, and iteration that is in the body of the selected procedure:** Sequencing works by basically having the starting code run to initialize the game and the title/author guessed, then uses selection and iteration for every inputted letter for the hangman. The selection is the letter selected, while the iteration is the loop that updates the guessed title/author as well as mark if it was wrong based on the selection of letter.
- [x] **Calls to your student-developed procedure:** Will be called initially, and afterwards if they choose to select a "play again" option, and would be given both options to change either title/author or stay with current 'gamemode'.
- [x] **Instructions for output (tactile, audible, visual, or textual) based on input program functionality:** Output is basically the game saying whether or not letters/words are guessed.



## Answers to Written Response

Part A:
Part of Part | Question | Answer | 
--- | -------- | --------- |
I | Describe the overall purpose of the program | The purpose of this program is to essentially be an emulation of a hangman game. But provides two different topics to have the topic of the hangman be from. |
II | Describe what part of the program is being shown in the video | In the video, we will show the frontend of the code, displayed as html and how it works. |
III | Describes the input and output of the program demonstrated in the video | The inputs for the web version will be the buttons to choose which topic for the hangman, as well as the letters when guessing. The outputs are the drawing of the character if wrong, but also the filling in of the blanks if correct. |

Part B:
Part of Part | Question | Answer | 
--- | -------- | --------- |
I | The first program code segment must show how data have been stored in the list. | For here, we'll use one of our lists. `authors = ["stephen-king", "jk-rowling", "george-orwell", "mark-twain", "william-shakespeare", "roald-dahl", "rick-riordan", "dr-seuss"]`.  |
II | The second program code segment must show the data in the same list being used, such as creating new data from the existing data or accessing multiple elements in the list, as part of fulfilling the program’s purpose. |Here we have a code snippet. ![image](https://user-images.githubusercontent.com/45216311/154339997-a24e543c-3ba4-44f9-9fd8-e3acd261c103.png) |
III | Identifies the name of the list being used in this response | the `authors` list is being used in this response to basically select a random value in itself to set as the guessing word. |
IV | Describes what the data contained in the list represent in your program | The data in our list is essentially the possible 'words' the guessed 'word' can be for hangman, varying from different famous authors who are fairly well known. |
V | Explains how the selected list manages complexity in your program code by explaining why your program code could not be written, or how it would be written differently, if you did not use the list | Putting these in a list allow us to run through all its values and randomly select them. The issue with having our results come from an API or other source or format comes in the problem of spaces. On the frontend part of the html file, the spaces are very poorly formatted with how we designed it, therefore needing it to be in a specific format of all lowercase, and spaces are dashes. |

Part C:
Part of Part | Question | Answer | 
--- | -------- | --------- |
I | The first program code segment must be a student-developed procedure that: Defines the procedure’s name and return type (if necessary), contains and uses one or more parameters that have an effect on the functionality of the procedure, and implements an algorithm that includes sequencing, selection and iteration | ![image](https://user-images.githubusercontent.com/45216311/154349594-0c9ff284-b24f-4ec6-947a-d185ef5f4c3e.png) |
II | The second program code segment must show where your student-developed procedure is being called in your program | ![image](https://user-images.githubusercontent.com/45216311/154349757-b2351e78-7305-4bf2-9e67-4a081eae81d0.png) |
III |  Describes in general what the identified procedure does and how it contributes to the overall functionality of the program| The procedure `handleguess` essentially makes sure that a guessed letter(by button) is correctly processed as either correct or incorrect, and updates the picture, # of wrong guesses or the blanks. Without it, the game wouldn't actually work. |
IV | Explains in detailed steps how the algorithm implemented in the identified procedure works. Your explanation must be detailed enough for someone else to recreate it. | Essentially, the parameter 'choosenLetter' is required, and based on what button is pressed in the HTML part, the choosenLetter will be used respectively and updated so that it cannot be changed later. In another function, the guessed word is indexed and each letter in it is specifically set to >= 0 to identify it as a correct letter. All alphabet characters are initially set to -1, so that can be left alone while we update the correct letters to other values. This is done before the iteration to ensure that it is set up correctly, thus showing the requirement of sequencing this part of the code. The two options of iteration are evidently either a correct guess or incorrect one. The correct one runs two procedures that check if the game was won and update the word, while the incorrect one runs different procedures that update the drawing of the hangman as well as updating the amount of mistakes and checking if the game was lost on the mistake. The selection actually occurs at the very beginning with the user input of the buttons to select from, as that is the parameter of the function.  |

Part D:
Part of Part | Question | Answer | 
--- | -------- | --------- |
I | Describes two calls to the procedure identified in written response3c. Each call must pass a different argument(s) that causes a different segment of code in the algorithm to execute. | This is a bit hard with how we formatted this part. Unfortunately we set it so that the procedure is only set once, but gets repetitively recreated for all the letters in the alphabet and the space(-). However, if we were to break this up into parts, we can use the example of `stephen-king` as our guessed word, and have the `choosenLetter` options be `e` and `a`  |
II |  Describes what condition(s) is being tested by each call to the procedure | For each the call to the procedure, the condition is whether or not the letter is within the guessedword. For e, it would see that it is in the guessedword of `stephen-king`, but would not count it for `a` |
III | Identifies the result of each call | The result of `e` would be that it would update wherever `e` exists in the guessedWord and would check if the game was won, while `a` would increase the count of the mistakes as well as check if the amount of mistakes has reached the max, in which the game would end. |