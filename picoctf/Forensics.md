# 1. Trivial flag transfer protocol

> Figure out how they moved the flag.

## Solution:

- Its a network file with extension .pcapng
- Opened it using wireshark and in first few lines got this 
![alt text](image.png)
- I applied ROT13 on it... got to know about it after some random tweeks and GPT suggested to use ROT13 since its famous for CTF challenegs so I did it on ![cybershef](https://gchq.github.io/CyberChef/) 
- The output I got was: 
![alt text](image-1.png)
- Next i searched other data packets and found this: 
![alt text](image-2.png)
- Again applying ROT13 on it
![alt text](image-3.png)
- I tried many random things a extracted images via the following code.. but all were hazy

```bash 
kanot@LAPTOP-JUNVTUFJ:~/CTF$ dd if=tftp.pcapng of=picture1.bmp bs=1 skip=188254 count=$((1289958-188254))

kanot@LAPTOP-JUNVTUFJ:~/CTF$ dd if=tftp.pcapng of=picture2.bmp bs=1 skip=1289958 count=$((50157110-1289958))

kanot@LAPTOP-JUNVTUFJ:~/CTF$ dd if=tftp.pcapng of=picture3.bmp bs=1 skip=50157110
```

- Then i read the message again and searched up about about duediligence and something related... after some gpting got to know about various 


## Flag:

```
picoCTF{}
```

## Concepts learnt:

- Include the new topics you've come across and explain them in brief
- 

## Notes:

- Include any alternate tangents you went on while solving the challenge, including mistakes & other solutions you found.
- 

## Resources:

- Include the resources you've referred to with links. [example hyperlink](https://google.com)


***

# 2. tunn3l v1s10n

> Put in the challenge's description here

## Solution:

- Include as many steps as you can with your thought process
- You **must** include images such as screenshots wherever relevant.

```
put codes & terminal outputs here using triple backticks

you may also use ```python for python codes for example
```

## Flag:

```
picoCTF{}
```

## Concepts learnt:

- Include the new topics you've come across and explain them in brief
- 

## Notes:

- Include any alternate tangents you went on while solving the challenge, including mistakes & other solutions you found.
- 

## Resources:

- Include the resources you've referred to with links. [example hyperlink](https://google.com)


***

# 3. m00nwalk

> Put in the challenge's description here

## Solution:

- Include as many steps as you can with your thought process
- You **must** include images such as screenshots wherever relevant.

```
put codes & terminal outputs here using triple backticks

you may also use ```python for python codes for example
```

## Flag:

```
picoCTF{}
```

## Concepts learnt:

- Include the new topics you've come across and explain them in brief
- 

## Notes:

- Include any alternate tangents you went on while solving the challenge, including mistakes & other solutions you found.
- 

## Resources:

- Include the resources you've referred to with links. [example hyperlink](https://google.com)
