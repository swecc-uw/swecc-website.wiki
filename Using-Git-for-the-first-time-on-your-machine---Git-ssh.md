1. Check if you have an ssh key by running ls ~/.ssh. If you have any file(s) that display in the terminal and end with .pub, you have an ssh key. Note the name of your .pub file and skip to step 3

2. Generate a new SSH key by running:
`ssh-keygen -t rsa -C "local computer"`

3. Print your SSH key to the terminal by running:
`cat ~/.ssh/id_rsa.pub`

4. Highlight and copy the complete key (i.e., starting with ssh- and ending with your username and host)

5. Add your SSH key to GitHub 
- Navigate to your SSH Keys page by clicking on your avatar in the upper-right, then "Settings", then "SSH Keys" in the left-side menu.
- Paste your SSH key from Step 4 into the "Key" text box and give a "Title" to idenfity what machine the key is for.

6. Click the "Add key" button below "Title". 