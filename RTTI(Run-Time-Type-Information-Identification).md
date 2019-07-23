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

다음과 같이 map에 저장하기 위한 방식으로 사용할 수도 있지만 
자식 부모간의 상속에서 안정성을 확보하기 위해 쓰일 수 있다.

class A {

public:

 `virtual void vf(){}`

};

`class B : public A {};`

`class C : public A {};`

`class D : public A {};`

int main() {

` A *a[]={&B(), &C(), &D()};`

` cout<< typeid(*a[0]).name() << endl;`

 `cout<< typeid(*a[1]).name() << endl;`

 `cout<< typeid(*a[2]).name() << endl;`

}

다음과 같이 A로 형변환을 했지만 결과는 class B,C,D를 나타낸다.


