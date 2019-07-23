타 언어의 리플렉션과 비슷하다.
type_info, type_index를 사용한다.

우선
`#include <typeinfo>`
를 해줘야한다.

예시 1 :

`#include <iostream>`

`#include <typeinfo>`

int main()

{

    std::type_info const *ptr;
    {

        ptr = &typeid(int);

    }

    std::cout << ptr->name() << std::endl;
}

예시 2 : 

`#include <iostream>`

`#include <map>`

`#include <typeindex>`

int main()

{

    std::map< std::type_index, std::string > m =
    {
        { typeid(int), "int" },
        { typeid(double), "double"}
    } ;

    std::cout << m[typeid(int)] << '\n' ;
}