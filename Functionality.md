# Introduction 

In this section I will be discussing the different functionalities and the methods used to ensure they are optimised. In this task it was important to note that the piece of code would need to infinitely loop until the user specifies that they want to stop. I ran through many different methods to implement this feature and settled with what I thought to be the best one. I have included all the features that are required and specified within the spec. I will show the different methods that I have used and a state a brief summary on what they are doing in the code. Below is a very basic flowchart that describes the process of how the program runs. 

![image](https://github.com/CharlieG2904/CharlieGlover100172383/assets/145754784/76a6b89d-6833-4ec6-962a-e965ce84ad1d)


***

# Importing Necessary Libraries:

The code imports several Java libraries, including ArrayList, Iterator, List, and Scanner. These libraries are used for managing song data, iterating through collections, and receiving user input.

# Song Class:

- It represents a song with attributes such as title, artist, and the number of plays.
- Provides a constructor to initialize these attributes.
- Provides getters for the title, artist, and number of plays.
- Provides a method incrementPlays to increase the play count.
- Overrides the toString method to format and display song information.

# MusicStreamingService Class

- It maintains a list of Song objects as songList.
- Provides a constructor to initialize the songList.
- Provides methods for various operations:
- addSong: Adds a new song with a title, artist, and the number of plays to songList.
- removeSong: Removes a song by title from songList.
- printAllSongs: Prints a table of all songs in `songList, including title, artist, and plays.
- printSongsOverPlays: Prints a table of songs with plays over a certain threshold.

# addSong Method
The addSong method allows the user to input a song's title, artist, and plays, and it adds the song to the songList.

#removeSong Method
The removeSong method allows the user to input the title of a song to remove it from the songList.

#printAllSongs
The printAllSongs method displays a table of all songs in the songList.

#printSongsOverPlays
The printSongsOverPlays method allows the user to specify a threshold for the number of plays and displays a table of songs that exceed that threshold.

# Main Method

In the main method, an instance of the MusicStreamingService class is created, and several sample songs are added to the songList.
The program enters a loop where it continuously displays a menu with five options:
- Add a new song
- Remove a song
- Print all songs
- Print songs with plays over a threshold
- Exit

The user is prompted to choose an option by entering a number (1 to 5).
The program uses a switch statement to execute the corresponding action based on the user's choice:
Adding a new song
Removing a song
Printing all songs
Printing songs with plays over a threshold
Exiting the program
If the user enters an invalid choice, an error message is displayed, and they are prompted to try again.

# Evaluation 

There are many ways in which the functionality of this code can be greatly improved.

One of the main functionalities I would like to improve on is the way in which songs are stored. In the future I would like to use a database to store the songs. This way, It will allow for faster retrieval and will provide more efficient search operations. In this programme currently you can only have one songList. Using a DB would allow me to have multiple songLists which would greatly improve the functionality. 

Another functionality that I would like to use in the future would be providing some sort of GUI. Instead of printing out a physical menu, using a GUI would greatly improve user experience and make it far more user friendly. 

Finally, to improve the functionality further, I will improve the code organisation. Organising the code into separate files for a better structure and also to improve the maintainability. 