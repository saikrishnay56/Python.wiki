Welcome to the Python ICP 2 wiki!
1. Write a program, which reads height (feet.) of N students into a list and convert these heights to cm in a separate list:
N: No of students (Read input from user)

Ex: 	       L1: [5.2, 5.4, 5.6, 6.1]
Output: [158.4, 164.5, 170.6, 185.9]
Program Execution:
li=[]
N=int(input("N: No of students : "))
i=0
li1=[]
print("Enter heights in list:")
for i in range(N):
    li.append(float(input()))
    s=lambda f: f - f % 0.1
    li1.append(s(li[i] * 30.48))
print (li1)

Here, I have written this program by using list concept. I have taken li [] as the empty list. And ‘N’ as the integer for Input to enter Number of students. Also, another list ‘li1’ as the empty list. Then entering the heights in the list depends on the input of Number of students. Height. Is given as the float (5.2). by using the functionality, I executed the code. Here is the output
N: No of students: 4
Enter heights in list: [5.2, 5.4, 5.6, 6.1]
Output: [158.4, 164.5, 170.60,185.9].

2.. Given a non-negative integer num, return the number of steps to reduce it to zero. If the current number is even, you have to divide it by 2, otherwise, you have to subtract 1 from it.”
Example 1:
Input: num = 14
Output: 6

•Explanation: 
•Step 1) 14 is even; divide by 2 and obtain 7. 
•Step 2) 7 is odd; subtract 1 and obtain 6.
•Step 3) 6 is even; divide by 2 and obtain 3. 
•Step 4) 3 is odd; subtract 1 and obtain 2. 
•Step 5) 2 is even; divide by 2 and obtain 1. 
•Step 6) 1 is odd; subtract 1 and obtain 0.

Program Execution:
class Execute:
    def numberOfSteps (self, num: int) -> int:
        steps = 0
        while num > 0:
            if num % 2 == 0:
                num /= 2
            else:
                num -=1
            steps += 1
        return steps

result = Execute()
print(result.numberOfSteps(14))

Here, in this program, which is providing the number of steps to reduce it to zero.
Creating a class name as Execute. And the number of steps
Here If the number is greater than zero. Then check for the number is divided by 2 or not. If the number is divided by 2(num%2= =0) 
else num= -1. Where steps are incremented until the number becomes zero. The result is the number of steps taken for (14) is 6.

3.Write a python program to find the wordcount in a file for each line and then print the output. Finally store the output back to the file.
       Input: a file includes two line
       Python Course
       Deep Learning Course
  Output:
      Python: 1
      Course: 2
      Deep: 1
      Learning: 1
Program Execution:

fname = ("C:\\Users\\anil7\\OneDrive\\Desktop" "r")

test = open("test.txt", "r")
d = dict()
for line in test:
        line = line.strip()

        words = line.split(" ")
        for word in words:
                if word in d:
                        d[word] = d[word] + 1
                else:
                        d[word] = 1
for key in list(d.keys()):
        print(key, ":", d[key])

f = open("test.txt", "a+")
for key in list(d.keys()):
        f.write("\n")
        f.write(key)
        f.write(" : ")
        f.write(str(d[key]))
f.close()


Here, in this program, I have taken the new text file for storing sample data. And given fname = path of the text file. The file is opened using the open() function in the read mode, used for loop to read each line in the field and to traverse through the words list another for loop is used to traverse through the letters in the word. the letters provided by the user and the letter encountered over iteration are equal, the letter count is incremented. The final count of occurrences of the letter is printed. Finally, the output will store in back in the file what we have created.




