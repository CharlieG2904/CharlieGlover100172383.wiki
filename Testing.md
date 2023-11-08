# Testing Overview

When writing a program, it's important to thoroughly test it to ensure that it works as expected and is free of defects. Here are the main things I will be considering when writing my code: 

### Functionality Testing:
I will test the core functionality of my program. I will verify that it performs the intended tasks correctly and produces the expected results.

### Boundary Testing:
I am going to test the program with inputs at the boundary conditions. This includes testing with the minimum and maximum valid input values, as well as inputs just below and above these boundaries.

### Error Handling:
Another important factor would be to test how my program handles errors and unexpected situations. I will ensure that it provides appropriate error messages or recovers from errors without crashing.

# Main Testing

***

## Test 1
Code will output menu 

### Expected Outcome
- The menu will display
- The menu will be formatted correctly
- The menu will output all lines

### Actual Outcome
- Menu Displayed 
- Formatting was incorrect as a line was out of place

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/6115a7aa-b6bd-4e23-bb7f-e2df9b8717da)

### Fix
- Line was corrected
- Menu is displayed correctly

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/bc327905-eac4-4f2b-9eee-bd79e52a1207)

***

## Test 2
Songs are added to the array at the start of the program. These are the default songs

### Expected Outcome
- The songs are stated in the code
- The songs are added to the array "songList"
- The songs are stored in the array

### Actual Outcome
- The songs were added to the array
- There are no errors
- Evidence of this at the start of the program

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/5101a427-9393-4757-bf9b-686198725fc7)

### Evidence of pass

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/982a55ac-4cec-4328-9726-b157ee5b649c)

***

## Test 3
Adding a new song

### Expected Outcome
- User can enter "1" from the menu 
- User can enter the song name
- User can enter the artist name
- User can enter the number of plays
- Inputs are stored in the array (songList) 
- Display "Song added (name,artist,plays)"

### Actual Outcome
- "1" has been entered and brings up the correct prompt with no errors
- Song name is entered
- Song artist is entered
- Song plays is entered
- Displays that they have been added to the songList array

### Evidence of pass

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/62eb16cf-3778-4105-8feb-2a04cf85cea2)

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/456be1bd-3224-44ec-8196-d62861d187e7)

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/f3d78caf-d789-49b8-a496-53135da145a1)

***

## Test 4
Ensuring that the user cant enter string as number of plays

### Expected Outcome 
- User will enter string for number of plays
- program will crash and not allow user to proceed with program

### Actual Outcome
- User entered string
- Program crashed
- Error handling will be added

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/f4ac69ec-8556-4f0c-aa58-0da810a53fb6)

***

## Test 5
User can enter integers and strings to name and artist as songs and artist may contain numbers

### Expected Outcome
- User enters integers for name and artist
- Program doesn't crash
- Values are stored in the array

### Actual Outcome
- User has entered numbers for name and artist
- Program has continued 
- Values have been stored in the array and user has message has been displayed for confirmation 

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/cb6cb634-fc65-48b1-ad98-9063967455bd)

***

## Test 6
User can remove a song from the array 

### Expected Outcome
- "2" is entered 
- User is prompted to enter a song to remove from the array
- User enters song name
- Song is removed from array
- User is told that the song they have entered is removed

### Actual Result
- User enters "2"
- User enters name of the song
- Song is removed from array
- User is told that their song has been removed
- Loop continues

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/de0aab19-73ed-417a-bc8f-984899cf9beb)

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/592f6f9f-bb2a-4f74-b2b6-181852669607)

***

## Test 7 
Error handling for removing a song

### Expected Outcome
- User enters a song that is not stored
- Told that the song isnt fouund
- Looped back to menu 

### Actual Outcome 
- User enters incorrect song
- Told " Song not found"
- Looped back to menu

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/0dbfb005-7255-4769-825f-2cc744bda249)

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/dbeb46ab-cbaa-4649-bd61-befac945bb03)

***

## Test 8 
Loop is working correctly

### Expected Outcome
- Menu is appearing after every process has concluded

### Actual Outcome
- Program is looping correctly
- Menu appears after every process has ended

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/911ca644-619f-4a97-b8aa-1e75056d184f)

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/e7efe5a5-ca25-4642-81a7-0a735655ae1c)

***

## Test 9
Print all songs

### Expected Outcome
- User enters "3"
- Table of all songs is printed out of the array
- Table is formatted correctly
- Loops back to menu

### Actual Outcome 
- User enters "3" 
- Table of all songs is printed 
- formatting is correct and easy to read
- Loops back to menu

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/0d42ba09-6c3b-4473-a17a-d04ca4189c54)

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/4dee2acc-773b-4825-b98f-efd18bf6bfef)

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/5f7fcbf3-20d3-4380-b10c-5c70b3b4e75f)

***

## Test 10
Print songs with plays over a threshold

### Expected Outcome
- User enters "4" 
- User is asked to enter the minimum number of plays 
- Songs over that number of plays is displayed in a table
- Table is formatted correctly 
- Loops back to menu 

### Actual Outcome
- User enters "4" 
- Asks for a minimum number of plays
- Enters number
- Songs over that threshold are displayed 
- Table is formatted correctly 
- Works with all additional songs that are added
- Loops back to menu

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/4c1a76af-97ab-470b-98b1-7dc3b0a040c0)

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/6de979cf-6e0f-4164-9e47-64acb93f5423)

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/22adedda-69b8-4bee-b8aa-beeb30722973)

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/51d175a9-e986-4a93-aa0e-df408973c717)

***

## Test 11
Program exits

### Expected Outcome
- User enters "5" 
- Program exits and stops
- Prints to the user "Goodbye" 
- Loop has broken 

### Actual Outcome 
- User enters "5" 
- Program has exited and stopped
- Printed "Goodbye" 
- Loop has broken

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/46a1bad2-9cf5-4f0a-911a-745c459b1241)

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/41253355-55c2-4749-9466-75dabf388d6f)

***

## Test 12
Error handling for menu

### Expected Outcome
- User enters incorrect value 
- Displays "incorrect" 
- Loops back to menu 

### Actual Result 
- User enters incorrect value 
- Displays "invalid choice please try again" 
- Loops back to menu 

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/9cee1c01-d3c6-498e-9b0c-9e8020e6c50b)

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/c44f067e-cabd-4cdb-9a80-7256a03fe802)

## Test 13
Entering large numbers for number of plays 

### Expected Result
- Allows user to enter a large number for plays
- user enters "1"
- adds to array 
- Loops back to menu

### Actual Result
- Allows user to enter a large number for plays
- user enters "1"
- adds to array 
- Loops back to menu

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/ca931508-e72a-40ac-aa8f-ad3d0006c006)

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/9095d82b-806d-402c-a81e-245221bea0ce)




















