# Balanced Operators

```
int main() { int x = 2 * (vec[2] + 3); x = (1 + random()); }
---
operatorsFrom("int main() { int x = 2 * (vec[2] + 3); x = (1 + random()); }") ->
First char is "i", exclude. Output -> 
"" + operatorsFrom("nt main() { int x = 2 * (vec[2] + 3); x = (1 + random()); }")
---
operatorsFrom("nt main() { int x = 2 * (vec[2] + 3); x = (1 + random()); }")
First char is "n", exclude. Output -> 
"" + "" + operatorsFrom("t main() { int x = 2 * (vec[2] + 3); x = (1 + random()); }")
...
operatorsFrom("() { int x = 2 * (vec[2] + 3); x = (1 + random()); }")
First char is "(", include. Output -> 
"" + "" + "(" + operatorsFrom( ") { int x = 2 * (vec[2] + 3); x = (1 + random()); }" )
---
operatorsFrom(") { int x = 2 * (vec[2] + 3); x = (1 + random()); }")
First char is ")", include. Output -> 
"" + "" + "(" + ")" + operatorsFrom( " { int x = 2 * (vec[2] + 3); x = (1 + random()); }" )
---
"" + ... + "(" + ")" + "" + "{" + "" + ... + "(" + "" + "" + "[" + "]" + "" + ... + ")" + "" + ... + "(" + "" + "(" + ")" + ")" + "}" + "" ... + ")"
-> (){([])(())})
======
operatorsAreMatched("[(){}]") -> "()" exists, remove it and check whether rest is matched 
operatorsAreMatched("[{}]") -> "{}" exists, remove it and check whether rest is matched 
operatorsAreMatched("[]") -> "[]" exists, remove it and check whether rest is matched 
operatorsAreMatched("") -> true
      
1. Check if string is empty
   if (str.empty()) {
        return "";
    }
2.Extract first char and the rest
3.a. If first char is an bracket operator, include it in the return. return firstChar + operatorsFrom(rest)
  b. If first char is not a
```



#include <iostream>
#include <string>
using namespace std;

string operatorsFrom(string str);
bool operatorsAreMatched(string ops);

bool isBracketOperator(char ch) {
    return ch == '(' || ch == ')' ||
           ch == '[' || ch == ']' ||
           ch == '{' || ch == '}';
}

string operatorsFrom(string str) {
    if (str.empty()) {
        return "";
    }

    char first = str[0];
    string rest = operatorsFrom(str.substr(1));
    
    if (isBracketOperator(first)) {
        return string(1, first) + rest;
    } else {
        return rest;
    }

}

bool operatorsAreMatched(string ops) {
    if (ops.empty()) {
        return true;
    }

    if (ops.find("()") != string::npos) {
        int pos = ops.find("()");
        return operatorsAreMatched(ops.substr(0, pos) + ops.substr(pos + 2));
    }
    
    if (ops.find("[]") != string::npos) {
        int pos = ops.find("[]");
        return operatorsAreMatched(ops.substr(0, pos) + ops.substr(pos + 2));
    }
    
    if (ops.find("{}") != string::npos) {
        int pos = ops.find("{}");
        return operatorsAreMatched(ops.substr(0, pos) + ops.substr(pos + 2));
    }
    
    return false;

}

bool isBalanced(string str) {
    string ops = operatorsFrom(str);
    return operatorsAreMatched(ops);
}

int main() {
    string test1 = "int main() { int x = 2 * (vec[2] + 3); x = (1 + random()); }";
    string test2 = "(( [ a ] )";
    string test3 = "3 ) (";
    string test4 = "{ ( x } y )";
    string test5 = "[(){}]";
    string test6 = "";

    cout << "operatorsFrom test:\n";
    cout << operatorsFrom(test1) << endl;   // (){([])(())}
    
    cout << "\nisBalanced tests:\n";
    cout << "test1: " << (isBalanced(test1) ? "true" : "false") << endl;
    cout << "test2: " << (isBalanced(test2) ? "true" : "false") << endl;
    cout << "test3: " << (isBalanced(test3) ? "true" : "false") << endl;
    cout << "test4: " << (isBalanced(test4) ? "true" : "false") << endl;
    cout << "test5: " << (isBalanced(test5) ? "true" : "false") << endl;
    cout << "test6: " << (isBalanced(test6) ? "true" : "false") << endl;
    
    return 0;

}
