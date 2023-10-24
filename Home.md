# Music Streaming Service Java Application 
## This is a basic console application that emulates the main features of a music streaming service

 Here's an overview of what the code does:

1. Importing Necessary Libraries:
   - The code imports several Java libraries, including ArrayList, Iterator, List, and Scanner. These libraries are used for managing song data, iterating through collections, and receiving user input.

2. Song Class:
   - The `Song` class is defined to represent individual songs. Each song has attributes such as title, artist, and the number of times it has been played (plays). The class includes constructors to initialize song objects and methods to access and update these attributes.

3. MusicStreamingService Class:
   - The `MusicStreamingService` class manages a collection of songs in an ArrayList named `songList`.
   - It includes methods to add a new song, remove a song, print all songs, and print songs with plays over a certain threshold.
   - The `addSong` method allows the user to input a song's title, artist, and plays, and it adds the song to the `songList`.
   - The `removeSong` method allows the user to input the title of a song to remove it from the `songList`.
   - The `printAllSongs` method displays a table of all songs in the `songList`.
   - The `printSongsOverPlays` method allows the user to specify a threshold for the number of plays and displays a table of songs that exceed that threshold.

4. Main Method:
   - In the `main` method, an instance of the `MusicStreamingService` class is created, and several sample songs are added to the `songList`.
   - The program enters a loop where it continuously displays a menu with five options:
     - Add a new song
     - Remove a song
     - Print all songs
     - Print songs with plays over a threshold
     - Exit
   - The user is prompted to choose an option by entering a number (1 to 5).
   - The program uses a switch statement to execute the corresponding action based on the user's choice:
     - Adding a new song
     - Removing a song
     - Printing all songs
     - Printing songs with plays over a threshold
     - Exiting the program
   - If the user enters an invalid choice, an error message is displayed, and they are prompted to try again.

The program allows users to interact with the music streaming service, add and remove songs, and view song information based on their preferences. It continuously runs until the user chooses to exit.

***

## Main Features
These are the main features of what the application should do: 
- Add a new song to the list of songs
- Remove a new song from the list of songs
- Print a list of all the songs stored
- Print a list of songs over a given number of plays

***

# Evaluation
The code allows users to interact with the music streaming service through a text-based menu. Users can perform various tasks such as adding songs, removing songs, and viewing a list of songs with associated information, such as title, artist, and the number of times each song has been played.

### Advantages 
I believe that my code has a clear and organized structure. It neatly defines classes for individual songs and the music streaming service, adhering to object-oriented programming principles. The user interface is also user-friendly, presenting a menu that makes it easy for users to navigate and understand the available options. Using an array list is a robust way of managing the users inputs to make the code efficient. 

I have Displayed the outputs in well formatted tables so that the user can easily see the information they require based on the option they have chosen.
This is important for the user friendliness aspect. When the data is not outputted into well formatted tables, the data becomes lost and hard to read causing frustration for the user.

In my code I have also included error handling. Error handling is a great way to ensure the user cannot break the code. If an incorrect data type or answer is inputted into the console then instead of completely breaking the code, it will ask the user to input the correct value. For example this can be seen in my code. Such as displaying "Song not found" when attempting to remove a non-existent song and providing an error message for invalid menu choices.

The main program uses a loop to continuously prompt the user for input and react accordingly, ensuring the program doesn't exit until the user chooses to do so. Using loops allows me to re run the code until the user exits the program, allowing for an unlimited amount of inputs to be made. In this type of application this is useful as you don't have an end goal. 

The code includes sample songs, which makes it easy to test and understand the functionality of the program. By adding these defaulted songs, the user can display the songList and see the format in which it is displayed and that the array is actually storing. Songs can be removed from this default  list and songs can be added onto it. 

### Disadvantages
However, there are areas where I code could improve to make it more robust and user-friendly.
Firstly, implementing input validation to ensure that user inputs, such as play counts, are in the correct format and data type. This would enhance the user experience and prevent potential errors. 

Additionally, another improvement that I could add to the code would be adding additional user guidance. For example, telling them what to enter for the song threshold etc. Improving the user friendliness and guidance of a program is always important as they are the ones using the code and may not have any technical knowledge

Finally, the last improvement I would make would be to create a separate class for the songList. This way there could be various different songLists instead of just the one. Allowing users to not be restricted to just the one. 


***


In a nutshell, the program successfully meets the initial criteria and I have introduced a range of features that significantly improve its functionality. The outputs are in well formatted tables and the code does all the functions that are required. The testing process is well-documented, with extensive coverage for each method, including testing with diverse inputs to assess error and exception handling. The design choices have been carefully thought through and efficiently implemented, but there is room for potential code enhancements as mentioned in the above. 

