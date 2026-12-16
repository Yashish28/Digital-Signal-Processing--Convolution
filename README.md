# Digital-Signal-Processing--Convolution
## Aim:
                  To perform linear convolution using MAT LAB.
## Software Required:
MAT LAB R2012
## Algorithm:
Step 1: Open mat lab. Write the program.

Step 2: Read the first input sequence.

Step 3: Read the second impulse sequence.

Step 4: Plot the input sequences with x-label and y-label with suitable title. 

Step 5: Perform convolution for both the sequences using conv2() function.
  
Step 6: Plot the sequence with x-label and y-label with suitable title

Step 7: Terminate the program.

## PROGRAM: 
```
%Balaji v 212223050008

clc;
clear all; 
close all; 

% input sequence
a=-3;
x=[2,-1,2.7,2.6,3,6,3,5,-2];
n=a:1:length(x)+a-1;
figure(1);
stem(n,x);
xlabel('time');
ylabel('amplitude');
title('input sequence');

%𝑥[𝑛]={2,3,-1,2.6,-2.3,4.2,3.6} and ℎ[𝑛]={3,2,9,-4.7,-1.8,2.4,1.6,5.7}
% -3 [2,3,-1,2.6,-2.3,4.2,3.6] 0 [3,2,9,-4.7,-1.8,2.4,1.6,5.7]

% impulse sequence
b=-0;
y=[3,2,9,-4.7,-1.8,2.4,1.6,5.7];
m=b:1:length(y)+b-1;
figure(2);
stem(m,y);
xlabel('time');
ylabel('amplitude');
title('impulse response')

% LINEAR CONVOLUTION
z=conv2(x,y);
n1=a+b:1:length (z)+a+b-1;
figure(3);
stem(n1,z);
xlabel('time');
ylabel('amplitude');
title('linear convolution');
```

## OUTPUT:

<img width="1600" height="955" alt="image" src="https://github.com/user-attachments/assets/6d57cced-1ec2-46f8-8884-9c26efa6ecd8" />
<img width="1600" height="1017" alt="image" src="https://github.com/user-attachments/assets/335d53a5-a40a-47d1-8f8a-525eae78becb" />
<img width="1600" height="943" alt="image" src="https://github.com/user-attachments/assets/1c444f36-27fb-4fbf-9ecf-aa0b3eb0c0fe" />








## RESULT:
<img width="1534" height="1015" alt="image" src="https://github.com/user-attachments/assets/5a590bf5-5592-47f1-85c6-24c22f887aaf" />




