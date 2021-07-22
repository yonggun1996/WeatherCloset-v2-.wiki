# 그리드 레이아웃과 리사이클러 뷰를 같이 사용하는 방법

### 개요
네이버 쇼핑 api를 받아와 현재 기온에 맞는 옷을 더 보여주는 화면을 만들어야 했습니다.
30개의 옷을 15행 2열의 테이블 상태로 보여주고 싶었습니다.

### 처음에 내가 생각 했던 방법
처음에는 스크롤 뷰를 전체적으로 감싸고, 테이블 레이아웃을 동적으로 생성하고 데이터를 붙이는 과정을 생각했지만 쉽지 않았습니다.
그래서 다른 방법을 알아봤습니다. 이전에 리사이클러 뷰를 사용할 때 마지막에 리니어 레이아웃으로 붙였던 것을 GridLayout으로 바꾸는 방법을 찾았습니다.

- 참조한 블로그 : https://lktprogrammer.tistory.com/176

마지막에 어댑터를 만들어 xml에 선언한 리사이클러 뷰에 어댑터를 설정하고 레이아웃을 설정하는 코드 입니다.

```kotlin
val adapter = Fragment1OutAdapter(setting_closetList)
now_temp_rv?.adapter = adapter
//버튼을 누르면 여기서 화면이 전환되게끔
now_temp_rv?.layoutManager = LinearLayoutManager(context).also {
    it.orientation = LinearLayoutManager.VERTICAL
}
```

이 부분을 GridLayout으로 바꿉니다. 저는 코드를 이렇게 작성했습니다.

```kotlin
//이전에는 리니어 레이아웃을 이용했지만 이번에는 그리드 레이아웃을 사용
//context와 레이아웃의 열 개수를 인자로 보내 화면에 나타나게 한다
val gridLayoutManager = GridLayoutManager(applicationContext, 2)
val adapter = MoresearchAdapter(moresearchList)
binding.moresearchRecyclerview.adapter = adapter
binding.moresearchRecyclerview.layoutManager = gridLayoutManager
```

주석에서 설명한 대로 GridLayoutManager 클래스를 선언해 인자값으로 해당 context와 맞추고 싶은 열의 개수를 인자값을 보내
2열의 테이블을 리사이클러 뷰로 만들었습니다.