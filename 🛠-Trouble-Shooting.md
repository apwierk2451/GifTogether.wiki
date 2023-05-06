### 1. 탭, 네비게이션 버튼 오류

- 탭이 눌리지 않고, 네비게이션바 뒤로가기 버튼이 눌리지 않는 오류가 발생했습니다. 
- ContentView 에서 LoginView 에 onTapGesture { } 를 등록 해주었는데, 여기서 오류가 발생했습니다. 
- LoginView 내부에는 NavigationView 가 존재했고 TapGesture 가 여기에도 적용이 되어 원래의 기능을 상실하게 된 것 같습니다.
- onTapGesture { } 를 등록해줄 때는 항상 주의를 해주어야겠습니다. 
