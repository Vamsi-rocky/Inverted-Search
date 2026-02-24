🔎 Inverted Search Using C
📌 Project Overview

The Inverted Search project is a file indexing system developed in C that creates an inverted index for multiple text files.
It maps words to the files in which they appear, enabling fast and efficient search operations.

This technique is widely used in modern search engines like Google for quick data retrieval.

🚀 Features

📂 Index multiple .txt files

🔎 Search any word instantly

📊 Display indexed database

💾 Save database to a file

🔄 Update database from saved file

⚡ Fast searching using Hash Tables

🛠️ Technologies Used

C Programming

Hash Tables

Linked Lists

File Handling

Dynamic Memory Allocation

Structures & Pointers

🧠 How It Works

The program builds an Inverted Index using a Hash Table.

🔹 Data Structure Design
Hash Table (Array of 27 pointers)
        ↓
Main Node (Word)
        ↓
Sub Node (File Name + Word Count)

Each word is stored in a hash index based on its first character.
Each main node contains:

Word

File count

Link to sub nodes

Each sub node contains:

File name

Word occurrence count

📂 Project Modules

Create Database

Read multiple files

Extract words

Store in hash table

Display Database

Show all indexed words

Show file count and word count

Search Word

Search and display file details

Save Database

Store indexed data into a file

Update Database

Load saved database file

🖥️ Sample Input

Files:

file1.txt

hello world

file2.txt

hello vamsi
📤 Sample Output

Search: hello

Word Found!
File: file1.txt → Count: 1
File: file2.txt → Count: 1
⚙️ Compilation & Execution
gcc main.c create.c search.c display.c save.c update.c -o inverted_search
./inverted_search file1.txt file2.txt
🎯 Learning Outcomes

Strong understanding of Data Structures

Practical knowledge of Hashing

Improved pointer handling

Real-world file processing experience

Debugging and memory management skills

📌 Future Improvements

Case-insensitive search

Remove stop words

Support for large datasets

GUI version

Performance optimization

👨‍💻 Author

Donnemuddala Vamsi
C Developer | Embedded Systems Enthusiast
