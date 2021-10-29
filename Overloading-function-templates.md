**Template:**

- A template is a tool that reduces the efforts in writing the same code as templates can be used at those places.
- A template function can be overloaded either by a non-template function or using an ordinary function template.

**Function Overloading**: In function overloading, the function may have the same definition, but with different arguments. Below is the C++ program to illustrate function overloading:

```c++
// C++ program to demonstrate the
// function overloading
#include <bits/stdc++.h>
using namespace std;

// Function to calculate square
void square(int a)
{
	cout << "Square of " << a
		<< " is " << a * a
		<< endl;
}

// Function to calculate square
void square(double a)
{
	cout << "Square of " << a
		<< " is " << a * a
		<< endl;
}

// Driver Code
int main()
{
	// Function Call for side as
	// 9 i.e., integer
	square(9);

	// Function Call for side as
	// 2.25 i.e., double
	square(2.25);
	return 0;
}
```
Output:
```
Square of 9 is 81
Square of 2.25 is 5.0625
```
Explanation:
- In the above code, the square is overloaded with different parameters.
- The function square can be overloaded with other arguments too, which requires the same name and different arguments every time.
- To reduce these efforts, C++ has introduced a generic type called function template.