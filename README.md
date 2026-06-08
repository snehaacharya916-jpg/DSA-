#include <iostream>
#include <cmath>
#include <string>

using namespace std;

#define MAX 100

class Stack
{
    int top;
    int st[MAX];

public:
    Stack()
    {
        top = -1;
    }

    void push(int value)
    {
        if (top == MAX - 1)
        {
            cout << "Stack Overflow\n";
        }
        else
        {
            st[++top] = value;
        }
    }

    int pop()
    {
        if (top == -1)
        {
            cout << "Stack Underflow\n";
            return -1;
        }

        return st[top--];
    }

    bool isEmpty()
    {
        return top == -1;
    }
};

bool isOperator(char ch)
{
    return (ch == '+' || ch == '-' || ch == '*' ||
            ch == '/' || ch == '^');
}

int evaluatePostfix(string exp)
{
    Stack s;

    for (int i = 0; i < exp.length(); i++)
    {
        char ch = exp[i];

        // Skip spaces
        if (ch == ' ')
            continue;

        // Operand
        if (ch >= '0' && ch <= '9')
        {
            s.push(ch - '0');
        }

        // Operator
        else if (isOperator(ch))
        {
            int val1 = s.pop();
            int val2 = s.pop();

            switch (ch)
            {
            case '+':
                s.push(val2 + val1);
                break;

            case '-':
                s.push(val2 - val1);
                break;

            case '*':
                s.push(val2 * val1);
                break;

            case '/':
                s.push(val2 / val1);
                break;

            case '^':
                s.push(pow(val2, val1));
                break;
            }
        }
    }

    return s.pop();
}

int main()
{
    string exp ;

    cout << "Enter postfix expression: ";
    cin >> exp;

    int result = evaluatePostfix(exp);

    cout << "Result = " << result << endl;

    return 0;
} 