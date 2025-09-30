# Decrypt-an-encrypted-message
learned about cryptography and how encryption and decryption can be used to secure information online. You were also introduced to the Caesar cipher, one of the earliest cryptographic algorithms used to protect people’s privacy.
Scenario
In this scenario, all of the files in your home directory have been encrypted. You’ll need to use Linux commands to break the Caesar cipher and decrypt the files so that you can read the hidden messages they contain.

Here’s how you’ll do this task: First, you’ll explore the contents of the home directory and read the contents of a file. Next, you’ll find a hidden file and decrypt the Caesar cipher it contains. Finally, you’ll decrypt the encrypted data file to recover your data and reveal the hidden message.

Task 1. Read the contents of a file
The lab starts in your home directory, /home/analyst, as the current working directory.

In this task, you need to explore the contents of your home directory and read the contents of a file to get further instructions.

Use the ls command to list the files in the current working directory.
Two files, Q1.encrypted and README.txt, and a subdirectory, caesar, are listed:

analyst@9726e89f5565:~$ ls
Q1.encrypted  README.txt  caesar
analyst@9726e89f5565:~$ cat README.txt
Hello,
All of your data has been encrypted. To recover your data, you will need to solve a cipher. To get started look for a hidden file in the caesar subdirectory.

 Task 2. Find a hidden file
In this task, you need to find a hidden file in your home directory and decrypt the Caesar cipher it contains. This task will enable you to complete the next task.

First, use the cd command to change to the caesar subdirectory of your home directory:
Use the ls -a command to list all files, including hidden files, in your home directory.
analyst@ea480bd9af0c:~$ cd caesar
analyst@ea480bd9af0c:~/caesar$ ls -a
.  ..  .leftShift3

Hidden files in Linux can be identified by their name starting with a period (.).

Use the cat command to list the contents of the .leftShift3 file.
The message in the .leftShift3 file appears to be scrambled. This is because the data has been encrypted using a Caesar cipher. This cipher can be solved by shifting each alphabet character to the left or right by a fixed number of spaces. In this example, the shift is three letters to the left. Thus "d" stands for "a", and "e" stands for "b".

You can decrypt the Caesar cipher in the .leftshift3 file by using the following command:
analyst@ea480bd9af0c:~/caesar$ cat . .. .leftShift3
cat: .: Is a directory
cat: ..: Is a directory
Lq rughu wr uhfryhu brxu ilohv brx zloo qhhg wr hqwhu wkh iroorzlqj frppdqg:

rshqvvo dhv-256-fef -sengi2 -d -g -lq T1.hqfubswhg -rxw T1.uhfryhuhg -n hwwxeuxwh
analyst@ea480bd9af0c:~/caesar$ cat .leaftShift3
cat: .leaftShift3: No such file or directory
analyst@ea480bd9af0c:~/caesar$ cat .leftShift3 | tr "d-za-cD-ZA-C" "a-zA-Z"
In order to recover your files you will need to enter the following command:

openssl aes-256-cbc -pbkdf2 -a -d -in Q1.encrypted -out Q1.recovered -k ettubrute
Note: The tr command translates text from one set of characters to another, using a mapping. The first parameter to the tr command represents the input set of characters, and the second represents the output set of characters. Hence, if you provide parameters “abcd” and “pqrs”, and the input string to the tr command is “ac”, the output string will be “pr".
In this case, the command tr "d-za-cD-ZA-C" "a-zA-Z" translates all the lowercase and uppercase letters in the alphabet back to their original position. The first character set, indicated by "d-za-cD-ZA-C", is translated to the second character set, which is "a-zA-Z".

Note: The output provides you with the command you need to solve the next task!
You don’t need to copy the command revealed in the output. It will be provided in the next task.
Now, return to your home directory before completing the next task:
analyst@ea480bd9af0c:~/caesar$ cd ~

Task 3. Decrypt a file
Now that you have solved the Caesar cipher, in this task you need to use the command revealed in .leftshift3 to decrypt a file and recover your data so you can read the message it contains.

Use the exact command revealed in the previous task to decrypt the encrypted file:
Although you don't need to memorize this command, to help you better understand the syntax used, let's break it down.

In this instance, the openssl command reverses the encryption of the file with a secure symmetric cipher, as indicated by AES-256-CBC. The -pbkdf2 option is used to add extra security to the key, and -a indicates the desired encoding for the output. The -d indicates decrypting, while -in specifies the input file and -out specifies the output file. The -k specifies the password, which in this example is ettubrute.

Use the ls command to list the contents of your current working directory again.
The new file Q1.recovered in the directory listing is the decrypted file and contains a message.

Use the cat command to list the contents of the Q1.recovered file.

Conclusion
Great work! You now have practical experience in using basic Linux Bash shell commands to

list hidden files,
decrypt a Caesar cipher, and
decrypt an encrypted file.
This is an important milestone on your journey towards understanding encryption and decryption.
