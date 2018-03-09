Generally follow the google guidelines:
https://google.github.io/styleguide/cppguide.html

## Details that may differ from the google style guide
Use tabs. Curly braces are placed on the next line. A space should be present right after the "for", "if", "while" keywords.
C++ header files should have .hpp extension. Includes needed in a source file but not in it's header must be placed inside of the source file and not the header one. Lines longer than 80 symbols are not allowed.

Sample class:
```
class MyClass : public Parent
{
	T1 _myPrivateMember;

public:
	T2 MyPublicMember(T3 myArgument);
}
```