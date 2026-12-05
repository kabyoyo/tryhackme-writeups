# Side Quest 1

Hello,
Today we are going to explore the first Side Quest from Cypher Creek 2026

So here I am using my OWN device with VPN as an Attack box.
First, after starting the lab, I just got an IP address and didn't know what to do with it.
So first I tried to scan the IP using nmap.
The command is `nmap <IP>`

![pic1](https://github.com/kabyoyo/tryhackme-writeups/blob/main/image/adventofcyber26/sidequest/1/1.png?raw=true)

Here we can see 2 ports are open. The port 31337 seems kind of odd, let's check. Go to the browser and use the port.

![pic2](https://github.com/kabyoyo/tryhackme-writeups/blob/main/image/adventofcyber26/sidequest/1/2.png?raw=true)

Here we can see the yeti is asking us to play a game. We need to score, but it's too hard for a noob like me to score good. So I would like to cheat haha. I checked the inspect the page and went to debugger to find out there is a game.js. Thanks to Firefox's built-in script override, we can manipulate the data. (Just right-click on the game.js). We are going to save the file locally and in the startGame() function we are going to make the score 100. Just refreshed the page and clicked play to see the magic happen. We got our first flag!!

OK now we have a file recovery system. Here it says an example creekside_inn and if we try to check if there is any type of command execution... yeaaa WE GOT IT

![pic3](https://github.com/kabyoyo/tryhackme-writeups/blob/main/image/adventofcyber26/sidequest/1/3.png?raw=true)

Now let's check some files and keep going

![pic4](https://github.com/kabyoyo/tryhackme-writeups/blob/main/image/adventofcyber26/sidequest/1/4.png?raw=true)

Now if we do `cat ../user.txt` we can find the second flag.

The third hint says "the relay left notes itself. So let's make things easy and establish an RCE with shell. For this we are going to use revshells.com and use python3#2 here and in the IP we use our own IP and for the port let's leave it as 9001. Copy the code and paste it in the file recovery system. Now don't execute. We need to make sure we are listening to the reply or incoming calls right? In terminal type `nc -nvlp 9001`
OK now execute the code. WE GOT THE RCE now.

Now I was doing ls and checking the files and thought there might be some hidden files. But nothing in this pwd so let's check other. Just did `cd ..` and `ls -a`, okkk now we can see bash history. Let's check it with cat.

![pic5](https://github.com/kabyoyo/tryhackme-writeups/blob/main/image/adventofcyber26/sidequest/1/5.png?raw=true)

Now I see a flag_enum.txt and this is the 3rd Flag.

For fourth flag, I can see that there's a su operator command. But we don't know the password. So looking at the history there is a keygen and if we check the file, this generates the password so let's gen and login. To gen we use `python3 keygen.py` and now login.

OK now we are operator. We can use cat and get the 4th flag here.
But after playing a bit it seems like I can't run some codes or sudo. And when I read some files I figured that the maintenance folder gets auto executed after few seconds. So let's make another connection using revshell. Using bash this time let's create it using `echo "..."`. Before executing make sure to listen to the port using the `nc -nvlp <port>` command

![pic6](https://github.com/kabyoyo/tryhackme-writeups/blob/main/image/adventofcyber26/sidequest/1/6.png?raw=true)

Now we got a rootshell! OK I see a root folder. Let's get there. Here we can see a root.txt. This contains our last flag!

Great! The room is completed.
