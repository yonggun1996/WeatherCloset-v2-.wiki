# 코틀린에서 제공하는 코루틴 사용기

저는 프로그래밍을 하던 중 네이버 쇼핑 API를 끌어오는 메서드를 호출해 xml코드에 작성한 디자인에 소스를 입히려고 했습니다.

하지만 NetworkOnMainThreadException 이 발생했습니다. 네트워크 처리를 잘못해 발생하는 예외인데, 문제는 UI를 작업하는 스레드에서 네트워크 통신을 하려고 했기 때문에 예외가 발생했습니다.

다른 블로그에서는 스레드를 이용해 이 문제를 해결했습니다. 하지만 저는 코루틴을 이용해 코드를 작성했습니다.

- AndroidDeveloper 사이트에서 설명하는 코루틴

https://developer.android.com/kotlin/coroutines

특징은 다음과 같습니다.

1. 함수간의 일시 중단이 가능한 함수이며 현재 동작중인 스레드를 중단하지 않고 코루틴을 실행해 특정 함수를 중단시킬 수 있다.
2. 스레드는 OS단에서 컨택트 스위칭이 이뤄져 코드를 잘못 작성하면 교착상태에 빠질 수 있다. 그에 반해 코루틴은 유저가 관리하기 때문에 유지보수를 하기가 쉬워진다.

출처 : https://jess-m.tistory.com/25

다음 코드는 네이버 쇼피 API를 가져오고 가져온 데이터를 리사이클러 뷰에 설정하는 코드 입니다.

```kotlin
CoroutineScope(Dispatchers.Main).launch {//UI 작업을 하는 Main Dispatchers
    for(str in closetList) {
        var closjon = ""//json 데이터를 파싱한 결과

        var closetJSON = CoroutineScope(Dispatchers.Default).launch {//네이버 쇼핑 API를 Parsing하는 Default Dispatchers
            //서버단의 작업
            closjon = setInRecyclerView(str)
            println("JSON Parsing${str} : ${closjon}")
        }.join()//JSON 데이터를 가져올 때 까지 대기한다

        //ui단의 작업
        //작은 rv 작업

        setting_closetList.add(Fragment1OutData(str))

    }

    val adapter = Fragment1OutAdapter(setting_closetList)
    now_temp_rv.adapter = adapter
    //버튼을 누르면 여기서 화면이 전환되게끔
    now_temp_rv.layoutManager = LinearLayoutManager(context).also {
        it.orientation = LinearLayoutManager.VERTICAL
    }

}
```

바깥쪽에 위치한 CoroutineScope는 UI단의 작업을 위한 코루틴 입니다. CoroutineScope의 매개변수 Dispatchers.Main을 선언해 메인 스레드(UI를 다루는 스레드)에서 UI작업을 합니다.

안쪽 CoroutineScope는 네트워크 통신을 위한 코루틴 입니다. Dispatchers.Default를 선언해 백그라운드(사용자가 보이지 않는 네트워크단)에 json 데이터를 파싱합니다.

- 개인적으로 정리해본 코루틴 : https://www.notion.so/Kotlin-Coroutine-131681c56f334feca01c0535064e42ae