# 1. GDB baby step 1

> Can you figure out what is in the eax register at the end of the main function? Put your answer in the picoCTF flag format: picoCTF{n} where n is the contents of the eax register in the decimal number base. If the answer was 0x11 your flag would be picoCTF{17}.
> Disassemble this.

## Solution:

- I disassembled the file using ```objdump -d -Mintel debugger0_a``` command which gave me:

```
0000000000001129 <main>:
    1129:       f3 0f 1e fa             endbr64
    112d:       55                      push   rbp
    112e:       48 89 e5                mov    rbp,rsp
    1131:       89 7d fc                mov    DWORD PTR [rbp-0x4],edi
    1134:       48 89 75 f0             mov    QWORD PTR [rbp-0x10],rsi
    1138:       b8 42 63 08 00          mov    eax,0x86342
    113d:       5d                      pop    rbp
    113e:       c3                      ret
    113f:       90                      nop
```
- The question told us that there is hex value at eax register which was provided `0x86342`. 
- I used [this_website](https://www.easycalculation.com/hex-to-integer.php) to convert hex

## Flag:

```
picoCTF{549698}
```

## Concepts learnt:

- ```objdump -d -Mintel filename``` can be used to disassemble using objectdump disassembler using the intel syntax
- Information about objdump collected from man page: 
    - objdump - display information from object files
    - objdump displays information about one or more object files. The options control what particular information to display.  
    - This information is mostly useful to programmers who are working on the compilation tools, as opposed to programmers who just want their program to compile and work.
    - -d stands for disassemble 
    - Display the assembler mnemonics for the machine instructions  from  the  input  file. This option only disassembles  those  sections which are expected to contain instructions
- In Unix shell arithmetic ($((...))), you can specify a number’s base as base#value.
- So 16#FF means “FF in base 16,” which the shell automatically converts to base 10 (decimal) → 255

## Notes:

- Used GPT to learn about ```echo $((16#HEXVALUE))``` command which can be used in the console to convert base 16 to integer 
- Common types of assembly languages include:
    - x86 / x86-64 Assembly → used in Intel & AMD processors (most PCs).
    - ARM Assembly → used in smartphones, Raspberry Pi, Apple Silicon, etc.
    - MIPS Assembly → used in routers, embedded systems.
    - RISC-V Assembly → open-source modern architecture.
    - PowerPC Assembly → used in older Macs, game consoles.
- If your file has no extension, you can identify its assembly type using:
`file filename`

- Another possible solution learnt via the hints is the use of gdb which needs to be installed first. I installed the gdb and then ran `gdb debugger0_a` latter we just tell it to disassemble main and it does so. 

## Resources:

- For hex conversion [easy_calculation website](https://www.easycalculation.com/hex-to-integer.php)


***

# 2. Challenge name

> For what argument does this program print `win` with variables 83, 0 and 3? File: chall_1.S Flag format: picoCTF{XXXXXXXX} -> (hex, lowercase, no 0x, and 32 bits. ex. 5614267 would be picoCTF{0055aabb})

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

# 3. Vault Door 3

> This vault uses for-loops and byte arrays. The source code for this vault is here: VaultDoor3.java

## Solution:

- So in this code we are taking user input `userInput`.
- Then we are performing the operation `String input = userInput.substring("picoCTF{".length(),userInput.length()-1);` and declaring a new variable input. 
- Simplifying this: 
    - `String input = userInput.substring("picoCTF{".length(),userInput.length()-1);`
    - `String input = userInput.substring(8,userInput.length()-1);`
- Now we as the user enter something which is greater than 8 and contains the thing... i.e. except the flag picoCTF{} 
- So input is simply slicing of the flag content we need... 
- Now this is passed into checkPassword function 
- flag conetnt length should be 32 - New information 
- we just made an empty buffer array to store characters 
- now we perform some operations to buffer and later convert it into string and check it with `jU5t_a_sna_3lpm18g947_u_4_m9r54f`
- Now let's just retrace what happened from bottom 
- Reversed the things fropm bottom and replaced the password and buffer....
- This time we are assigning to an expty array of password using the buffer by reverse engineering

```
class Main{    
    public static void main(String args[]){
            char[] password = new char[32];
            String buffer = "jU5t_a_sna_3lpm18g947_u_4_m9r54f";
            int i;
            for (i=31; i>=17; i-=2) password[i] = buffer.charAt(i);
            for (i=16; i<32; i+=2) password[46-i] = buffer.charAt(i);
            for (i=8; i<16; i++) password[23-i] = buffer.charAt(i);
            for (i=0; i<8; i++) password[i] = buffer.charAt(i);
            System.out.println(new String(password));
        }
}
```

## Flag:

```
picoCTF{jU5t_a_s1mpl3_an4gr4m_4_u_79958f}
```

## Concepts learnt:

- Use of substring in java.... which is similar to slicing  
- Use of .charAt() in java for strings while normal indexing works for arrays
- We use new keyword for variable declaration

## Notes:

- None

## Resources:

- None - Just GFG for knowing the basic fucntion of java


***