### 앞서 READ.ME에서도 이야기 했지만 진행하던 프로젝트에서 스토어 기능을 추가하기 위해 BottomnavigationView를 사용을 했고, 그를 사용하기 위해 Fragment를 사용해야 했습니다. 이 페이지에서는 프래그먼트에 대한 설명, 액티비티와 프래그먼트의 차이를 쓰고자 합니다.

# 1. Activity와 Fragment는 무엇인가?

- Activity : 안드로이드 폰에 나타나는 화면 그 자체를 말합니다.
- Fragment : 하나의 Activity에 결합할 수 있는 조각이라고 생각하면 될 것 같습니다. 어떠한 Activity에 결합해 여러개의 화면(프래그먼트)을 보여줄 수 있으며 꼭 액티비티와 결합을 해야합니다.

# 2. Fragment 생명주기
![fragment 생명주기](https://user-images.githubusercontent.com/68115246/117924219-5a511f00-b330-11eb-8f91-c2e5e0cc4e19.PNG)

- OnAttch() : Fragment가 Activity에 붙을 때 시작이 됩니다. 참고로 인자값이 Context값이 주어집니다.
- OnCreate() : Fragment를 생성할 때 시스템에서 OnCreate()를 호출합니다.
- OnCreateView() : Fragment와 연결한 xml 화면을 넘기는 메소드 입니다.
- OnActivityCreate() : Activity와 Fragment의 뷰가 모두 생성된 상태로 각종 view를 변경할때 이 메소드에서 해야합니다.
- OnStart() : 유저에게 Fragment가 보이도록 해줍니다.
- OnResume() : 유저와 프래그먼트가 상호작용이 가능하게 되는 부분입니다.
- OnPause() : 유저가 프래그먼트를 떠난다는 첫 번째 신호를 받는 메소드입니다. 여기서 사용자의 변경사항을 기록을 합니다.
- OnStop() : 다른 액티비티가 화면을 완전히 가리게 될 경우 호출하는 메소드입니다. 유저가 다시 해당 액티비티를 호출하면 다시 복원될 수 있는 상태입니다.
- OnDestoryView() : 프래그먼트와 관련된 View를 완전히 제거되는 단계입니다.

※ 이미지 출처 : https://developer.android.com/guide/components/fragments?hl=ko
※ 설명을 참고한 블로그 : https://developer88.tistory.com/69