# CSS385A-Program-3
Demo Video link: https://drive.google.com/drive/folders/17aC6He-KyyXzbU1I7R52VFAs-G30FENO?usp=sharing
"S" to save, "L" to Load;

3 storage mechanisms: 
1.PlayerPrefs
Pros: Easy to use, cross-platform support, and persistent storage, making it suitable for storing small amounts of data.
Cons: Supports only basic data types; storing large amounts of data can reduce performance; data is insecure and susceptible to modification; data may not be saved when it crash.
2.JSON:
Pros: Concise, easy to read, cross-platform, and suitable for storing game settings and data, making it easy for people to edit and programs to read.
Cons: No annotation support, which can make files difficult to maintain. Handling complex data structures is less intuitive. Functions or classes cannot be directly stored.
3.Binary File:
Pros: Read fast, suitable for large data or game saves that need to be kept private.
Cons: Cannot be directly read; currently not work in the newer versions of Unity.

I use JSON to implement save and load functionality because it is simple and fit to the current stage of 2D game. JSON makes it easy to store player data and easy to testing and modification.
