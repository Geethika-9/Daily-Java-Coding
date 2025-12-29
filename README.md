Given an integer x, return true if x is a palindrome, and false otherwise.
class Solution {
    public boolean isPalindrome(int x) {
        int temp=x,rev=0,rem=0;
        if(x<0)
        {
            return false;
        }
        while(x>0)
        {
            rem=x%10;
            rev=rev*10+rem;
            x=x/10;
        }
        if(temp==rev)
        {
            return true;
        }
        else
        {
            return false;
        }
        
    }
}

This program checks whether a given integer is a palindrome.

How the Code Works:

Store the original number

int temp = x;


The variable temp keeps a copy of the original number so it can be compared later with the reversed number.

Handle negative numbers

if (x < 0) {
    return false;
}


Negative numbers cannot be palindromes because of the - sign.

Reverse the number

while (x > 0) {
    rem = x % 10;
    rev = rev * 10 + rem;
    x = x / 10;
}


x % 10 extracts the last digit.

rev * 10 + rem builds the reversed number.

x / 10 removes the last digit from the number.

Compare original and reversed values

if (temp == rev) {
    return true;
} else {
    return false;
}
If the reversed number is equal to the original number, it is a palindrome.
output:
Input: 121
Process: Reverse → 121
Output: true
Input: -121
Output: false
