Welcome to the Project2AddressBookApplication wiki!

Team:
Andrian Anderson, 
Priyanka Gopal, 
Andrea Labra, 
Arshdeep Singh 

Description give a detailed description of how your system works including:

State of System: Our system performs a GUI interface that reads from a database table called ADDRESSENTRYTABLE. The functionality is working perfectly we have "Display", which displays the Address Entries. Second, we have another functionality "New" which added and update new entries to the data table. The last functionality is "Remove" which removes and updates the data table.

List of Classes: For this project, we have an AddressEntry Application that has been made TreeMap and Treeset data structure. Reason for selecting those as a data structure is that they are perfect for the requirements. Both Trees have a nature of sorting and setTree helps in avoiding duplicating which is also a requirement. For operations like add, remove, finding, the time complexity is O(log n where n is a number of elements present in TreeMap. TreeMap always keeps the elements in a sorted(increasing) order.

Scrum Board: (We used Notion to keep track of our work) 

<img width="1244" alt="Screen Shot 2022-03-21 at 11 48 58 PM" src="https://user-images.githubusercontent.com/65309888/159423995-10471d06-5c3b-451e-bb11-f576f59d26c1.png">

Code Documentation Posting of JavaDoc code to your server account. Turn in URL to website. Every class, its variables and methods MUST be documented/described --not just listed.
JavaDoc - file:///Users/andrealabraorozco/IdeaProjects/Project222AddressBookApplication/index.html 

Design contains the following
Interface Design: Show the mockups you created BEFORE you coded anything AND show the actual Interface in a screenshot. If there are any differences discuss why this is the case below the images
[Cs401-p2.pdf](https://github.com/adbsinghz/Project2AddressBookApplication/files/8326229/Cs401-p2.pdf)



Code Design:

UML Class Hierarchy Diagram: 
<img width="695" alt="Screen Shot 2022-03-21 at 11 41 20 PM" src="https://user-images.githubusercontent.com/65309888/159422884-4a676f70-14e7-4caa-83c2-fdcd20e46072.png">


Working: screenshots showing your Java Application working (capture screen dumps into a word document) for the following cases:
Work Instance 1: Read in entries from database followed by listing. The database must contain a minimum of 5 addresses. Place screenshots of database table and output shown in GUI of program here.
<img width="1433" alt="Screen Shot 2022-03-22 at 12 33 46 AM" src="https://user-images.githubusercontent.com/65309888/159432519-5df08bfe-20a0-4fc7-af1e-d24fbb0e68c1.png">


Work Instance 2: immediately following D.1 do an addition of new AddressEntry object followed by a listing
Show result in ADDRESSENTRYTABLE database table.
Place screenshots of UPDATED (has a new entry) database table AND output shown in GUI of program here.
<img width="1440" alt="Screen Shot 2022-03-22 at 12 36 25 AM" src="https://user-images.githubusercontent.com/65309888/159432456-a7dde96d-1919-4e01-bf84-9de47aedc20d.png">


Work Intsance 3: immediately folllowing D.2 do a removal of a entry followed by a listing 
Place screenshots of UPDATED (has removed an entry) ADDRESSENTRYTABLE database table AND output shown in GUI of program here.
<img width="1440" alt="Screen Shot 2022-03-22 at 12 37 28 AM" src="https://user-images.githubusercontent.com/65309888/159432593-2390ce5b-9ccb-47ea-a190-5c67238bf388.png">


Work Instance 4: immediately followin D.3 do a find using input that should retrieve at least one entry. Now do a find using input that should retrieve no entries.
Place screenshots of each find here. 
<img width="1433" alt="Screen Shot 2022-03-22 at 12 33 46 AM" src="https://user-images.githubusercontent.com/65309888/159432860-7b11690f-a8b9-4c19-99ea-ae2cb94458f4.png">


Demonstration Give YouTUBE video link that shows a compelte demonstration of the use of your application
instructions on how to install , build and run 
https://youtu.be/6b804l5yEpo