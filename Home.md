# Welcome to the ISC3U-Assignment2 wiki!

## What is this program?
This program stores encrypted passwords for 3 different users:
* **User:** Bob
   * **Pass:** joesucks

* **User:** Joe
   * **Pass:** bobsucks

* **User:** Admin
   * **Pass:** superuser

Once the user inputs a password, that password is then encrypted using the [Ceaser Cipher](https://en.wikipedia.org/wiki/Caesar_cipher) with a key of 13 (meaning each letter is rotated 13 places in the english alphabet.). This is then compared to the encrypted password in the /data/ directory. However there is currently an [issue](https://github.com/kwood3/ISC3U-Assignment2/issues/1) when comparing these passwords.

Once the user is logged in, they enter an exercise selection screen, where they can choose what processing exercise to run. Each user has different privileges:

* **Bob:** Can run exercises 1-6
* **Joe:** Can run exercises 7-12
* **Admin:** Can run any exercise (1-12)

## Here is a preview:
![](https://github.com/kwood3/ISC3U-Assignment2/blob/master/Assign2/ProgramPreview.gif)
