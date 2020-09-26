* 우선 DoRegister, registerSuccess, registerForm 총 3개의 파일을 create해서 프로젝트를 완성했습니다.
* registerForm은 register을 진행하는 view와 registerSuccess는 register을 한 뒤 정보확인 겸 성공했을 때의 view이며, DoRegister servlet에서 관리합니다.
* DoRegister servlet은 회원가입을 하고 회원가입 정보를 customer데이터에 보내기 때문에 doPost()로 POST method만 사용하였습니다. 
* 만약 이 프로젝트를 추가하여, 기족 회원가입되어있는 회원정보를 GET하여서 같은 이메일을 사용하는 중복 회원이나, 같은 아이디를 사용하는 회원 등 회원 정보를 비교한 뒤 registerFail Form을 만들거나,좀 더 회원가입의 단계를 높여 프로젝트를 만들어도 좋을 것 같다고 생각했습니다.  