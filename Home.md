Welcome to the CTF-Some_Assembly_Required_1_walkthrough wiki!

# CTF-Some_Assembly_Required_1_walkthrough

# **SOLUTION**

***

### Step-1:- 
while viewing the page source of the website by right click on the website page and clicking on "view page source". we have found a file in the page source i.e, "**G82XCw5CX3.js**"

![page_source](https://user-images.githubusercontent.com/115697309/198332120-7ca38af8-f966-48ee-9561-bac9641ac823.png)

### Step-2:-
By clicking on the link we can see that there is some data in it in the form of a list and , in that data we can observe that there is a hidden folder inside the website and the name of the folder is mentioned in the list of data i.e, "**./JIFxzHyW8W**"

![hidden_data](https://user-images.githubusercontent.com/115697309/198333401-61198b61-ad71-4950-9412-f9ddbf77daa5.png)

### Step-3:-
By visiting the hidden folder , automatically the website going to download some binary file into our system.
And the link is **http://mercury.picoctf.net:15472/JIFxzHyW8W**

![hidden_binary_file](https://user-images.githubusercontent.com/115697309/198334890-4c91183e-4643-4627-8648-69f10f948b8e.png)

 ### Step-4
Go to the downloaded file location and view the file by using cat command i.e, 

![command](https://user-images.githubusercontent.com/115697309/198336898-bcab689b-ddbb-482e-8466-765693166b83.png)

### Step-5
After using the command we can observe that the flag is inside it.

![flag](https://user-images.githubusercontent.com/115697309/198337726-e66542b4-6160-4cb5-bf0f-fadd05516477.png)

The final flag is "**picoCTF{c733fda95299a16681f37b3ff09f901c}**".