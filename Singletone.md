1. 하나의 프로그램 내에서 공통적으로 쓰이는 자원을 관리
2. 저장하는 역할을 할 때 사용하거나 Connection Pool, Thread Pool과 같은 관리를 하는 (State Pattern) 클래스의 메인의 경우

class DynamicSingleton {

	public:
		DynamicSingleton(){};
		DynamicSingleton(const DynamicSingleton& arg);
	private:
		static DynamicSingleton* instance; 

		static DynamicSingleton* GetInstance() {
				if(instance == nullptr) {
					instance = new DynamicSingleton();				
					return instance;
				}
		}
};

`DynamicSingleton*  DynamicSingleton::instance = nullptr;`


