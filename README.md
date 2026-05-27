# cclass
# Name: VINOLIA ALAINA. R
# Reg No. 212224240184

## 1. Write a program to read a string and count the number of vowels using a separate function.
```
#include<stdio.h>

int vowelCount(char str[])
{
    int i, count = 0;

    for(i = 0; str[i] != '\0'; i++)
    {
        if(str[i]=='a'||str[i]=='e'||str[i]=='i'||
           str[i]=='o'||str[i]=='u'||
           str[i]=='A'||str[i]=='E'||str[i]=='I'||
           str[i]=='O'||str[i]=='U')
        {
            count++;
        }
    }

    return count;
}

int main()
{
    char str[100];

    printf("Enter a string: ");
    scanf("%[^\n]", str);

    printf("Number of vowels = %d", vowelCount(str));

    return 0;
}
```
# OUTPUT:
<img width="622" height="204" alt="image" src="https://github.com/user-attachments/assets/0262d5c3-2b76-4d9b-98aa-0ac349c41b21" />


## 2. Write a function to reverse a string without using library functions like strrev().
```
#include<stdio.h>

void reverse(char str[])
{
    int i, len = 0;

    while(str[len] != '\0')
    {
        len++;
    }

    printf("Reversed string: ");

    for(i = len - 1; i >= 0; i--)
    {
        printf("%c", str[i]);
    }
}

int main()
{
    char str[100];

    printf("Enter a string: ");
    scanf("%[^\n]", str);

    reverse(str);

    return 0;
}
```

# OUTPUT:
<img width="533" height="191" alt="image" src="https://github.com/user-attachments/assets/8ecb1c52-093f-4a58-b03e-32004224eed9" />

## 3. Write a program to check whether a given string is palindrome or not using functions.
```
#include<stdio.h>

int palindrome(char str[])
{
    int i, len = 0;

    while(str[len] != '\0')
    {
        len++;
    }

    for(i = 0; i < len/2; i++)
    {
        if(str[i] != str[len-i-1])
        {
            return 0;
        }
    }

    return 1;
}

int main()
{
    char str[100];

    printf("Enter a string: ");
    scanf("%[^\n]", str);

    if(palindrome(str))
        printf("Palindrome");
    else
        printf("Not Palindrome");

    return 0;
}

```
# OUTPUT:
<img width="534" height="232" alt="image" src="https://github.com/user-attachments/assets/c2274323-aa76-4896-97d7-b52b4a0d2290" />

## 4. Write a function to calculate the length of a string manually.
```

#include<stdio.h>

int stringLength(char str[])
{
    int count = 0;

    while(str[count] != '\0')
    {
        count++;
    }

    return count;
}

int main()
{
    char str[100];

    printf("Enter a string: ");
    scanf("%[^\n]", str);

    printf("Length of string = %d", stringLength(str));

    return 0;
}
```
# OUTPUT:
<img width="567" height="219" alt="image" src="https://github.com/user-attachments/assets/63d90f19-3daa-4fbc-854b-22b0d4a26826" />

## 5. Write a function to count the number of words in a sentence.
```
#include<stdio.h>

int wordCount(char str[])
{
    int i, count = 1;

    for(i = 0; str[i] != '\0'; i++)
    {
        if(str[i] == ' ')
        {
            count++;
        }
    }

    return count;
}

int main()
{
    char str[100];

    printf("Enter a sentence: ");
    scanf("%[^\n]", str);

    printf("Number of words = %d", wordCount(str));

    return 0;
}
```
# OUTPUT:
<img width="546" height="223" alt="image" src="https://github.com/user-attachments/assets/d70cbde6-324c-4b52-b9fe-c915698476c8" />

