
# Skill Assessment 1

## AIM:
Write an assembly language program in 8086 to reverse the elements of an array and store the reversed array in another memory location.


## APPARATUS REQUIRED:
- Personal Computer  
- DOSbox Software  

## PROGRAM:

### Reversing an array:

```
DATA SEGMENT
    org 50h                  
    arr db 10h, 20h, 30h, 40h, 50h    

    org 60h                  
    rev db 5 dup(?)          
DATA ENDS

CODE SEGMENT
ASSUME CS:CODE, DS:DATA

START:
    mov ax, DATA
    mov ds, ax                

    lea si, arr               
    lea di, rev               
    mov cx, 5                 

    add si, cx
    dec si                   

REVERSE_LOOP:
    mov al, [si]
    mov [di], al
    dec si
    inc di
    loop REVERSE_LOOP

    mov ah, 4Ch
    int 21h
CODE ENDS
END START


```

## Program in DOSbox: 

<img width="643" height="405" alt="image" src="https://github.com/user-attachments/assets/53988da9-3a19-45aa-8589-cbb0d4b9435d" />
<img width="637" height="214" alt="image" src="https://github.com/user-attachments/assets/111c31a1-e297-4cf1-8e17-8ab4e4d19421" />


## OUTPUT:

![WhatsApp Image 2025-10-24 at 08 53 56_ce807498](https://github.com/user-attachments/assets/f8360391-3802-41ce-b411-9e5f4ebaf37c)


## RESULT:
Thus ,The program to reverse the elements of an array and store the reversed array in another memory locationwas was done and shown the output.
