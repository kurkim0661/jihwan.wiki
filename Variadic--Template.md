가변인자 템플릿

 가변인자 템플릿은 템플릿의 타입 인자의 종류 및 개수가 가변적인 것을 말한다.
`
`#include <iostream>`

`template <typename ... Types>`
`class foo {};`
`template <typename ... Types>`
`void goo(Types ...args) {}`

`void main(int argc, char* argv[]) {`
 `foo(`
 `goo(1,2,3,4);`
 
`}`


`