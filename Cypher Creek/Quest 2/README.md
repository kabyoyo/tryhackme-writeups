# Side Quest 2: Box Office

Hello!
Today we are doing Side Quest 2: Box Office from TryHackMe.

Today we have a video. From the text on the web page, we have a hint that there is something inside the video. But watching the video I found nothing. I thought, why don't I try to see if there is any hex with a message, as the yeti in the video said, "Look deep within. It's the game that we play." So I dug deep; I used a website to get the hex of the video and tried looking for the "free" atom inside.

![pic1](https://github.com/kabyoyo/tryhackme-writeups/blob/main/image/adventofcyber26/sidequest/2/1.png?raw=true)

By doing so we got the message inside. It's kind of a riddle. Thought about it for five to ten min and figured it says "strike the head," which might mean the header bytes, and says "sixty-four runes overwrite." Maybe it's asking us to overwrite the first 64 bytes.
So I did what I was told and used the commands below:

![pic2](https://github.com/kabyoyo/tryhackme-writeups/blob/main/image/adventofcyber26/sidequest/2/2.png?raw=true)

```bash
# 1. Create a fresh copy
cp challenge-179481296558.mp4 chal_fixed

# 2. Save your extracted 64-byte hex string into a file named payload.hex
echo "YOUR_EXTRACTED_HEX_STRING_HERE" > payload.hex

# 3. Overwrite the first 64 bytes of the new copy
xxd -r -p payload.hex | dd of=chal_fixed bs=1 seek=0 conv=notrunc
```

![pic3](https://github.com/kabyoyo/tryhackme-writeups/blob/main/image/adventofcyber26/sidequest/2/3.png?raw=true)

Then we verify our headers with `readelf -h chal_fixed` to check. Now to set permissions we use `chmod +x chal_fixed`. Now run the file and we get the game. Run the command `./chal_fixed`.

Play the game and get the flag!

That's it for this room! Good hunting.
