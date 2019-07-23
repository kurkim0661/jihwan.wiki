가변인자 템플릿

 가변인자 템플릿은 템플릿의 타입 인자의 종류 및 개수가 가변적인 것을 말한다.

`#include <iostream>`

`template <typename T , typename ... types>`

void foo() {

	printf("end\n");

}

void foo (T data, types ... args) {

	cin<<data<<' ';
	foo(args...);

}

함수 오버로딩을 통해서 매개변수가 없을 때를 정의해 놓아야한다...