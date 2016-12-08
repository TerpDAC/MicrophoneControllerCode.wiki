1. Create a PythonAnywhere account, if you don't have one yet!
2. Once you are logged in, create a web app.

   a. Select **No Template**, and then select **Python 3.5**.

   b. Click Finish to create your web app!

3. Now open a Bash console.

4. Create a SSH key for your PythonAnywhere environment!

   a. [Follow these AMAZING instructions][sshkey]! Instead of setting a passphrase, just press ENTER to leave it blank. Finally, skip the `ssh-agent` step - you don't need it!

   b. Run this command and copy the output: `cat ~/.ssh/id_rsa.pub`

   c. Go [here][gh-addkey] to add your SSH key. Paste the output you got into the giant box, give your key a good name (hint: "PythonAnywhere key"), tick the Write Access checkbox, and then click add.

5. Download the Git repo! Make sure you are in your home directory by running `cd`, then run this command: `git clone git@github.com:TerpDAC/MicrophoneControllerCode.git`

6. Now, go to your [PythonAnywhere Database manager][padbm], and add a password to your MySQL database.

[sshkey]: https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#platform-linux
[gh-addkey]: https://github.com/TerpDAC/MicrophoneControllerCode/settings/keys
[padbm]: https://www.pythonanywhere.com/user/terpdacdev/databases/