## 이번에 알게된 새로운 점은 BottomNavigationView를 사용하게된 방법을 알게 되었습니다.

### - 개요

기존에 계획했던대로 스토어, 현재날씨로 확인, 시간 설정후 확인을 해야하는 기능을 넣어야 했고 액티비티로만 구현은 해서 화면을 넘기는 방법보다는 프래그먼트를 갈아 끼우면서 화면을 보여주는 방법이 가볍다고 판단을 했고, 개인적으로 이러한 방법으로도 시도를 해보고 싶었습니다.

### 해당 자료들을 보고 따라해보고 공부했습니다.
- 도움이 된 블로그 : https://choheeis.github.io/%EC%95%88%EB%93%9C%EB%A1%9C%EC%9D%B4%EB%93%9C/2020/03/01/BottomNavigation.html
- 도움이 된 유튜브 : https://www.youtube.com/watch?v=R1yeoFk-quU

### 1. BottonNavigationView를 사용하기 위한 라이브러리를 implement합니다.

```
implementation "com.android.support:design:28.0.0"
```

### 2. BottomNavigation 바에 내용이 될 리소스를 만듭니다.
이 소스는 res - menu(새로운 폴더를 만들어야함) - item 코드를 작성하는 순서에 따라 만듭니다.

```
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto">

    <item
        android:id="@+id/store"
        android:enabled="true"
        android:title="스토어"
        android:icon="@drawable/ic_baseline_storefront_24"/>

    <item
        android:id="@+id/now_search"
        android:enabled="true"
        android:title="현재시간으로 확인"
        android:icon="@drawable/ic_baseline_access_time_24"/>

    <item
        android:id="@+id/setting_search"
        android:enabled="true"
        android:title="시간 설정후 확인"
        android:icon="@drawable/ic_baseline_more_time_24"/>

</menu>
```

title은 바에서 각각 화면의 제목이 되고, icon은 각각 화면을 대표하는 이이콘이 됩니다.(아이콘은 이미지를 저장하는 폴더 drawable에 오른쪽 마우스 클릭 후 Vector Set 항목을 클릭해 이미지를 저장 후 코드를 작성했습니다.)

### 3. layout 폴더에 있는 xml을 작성합니다.

각각의 화면이 될 FrameLayout과 아래 네비게이션 바가 될 BottonNavigationView를 설정합니다.(참고로 저는 LinearLayout을 사용했습니다.)

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:orientation="vertical">

    <FrameLayout
        android:id="@+id/bottomnav_framelayout"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_weight="9.5"></FrameLayout>

    <com.google.android.material.bottomnavigation.BottomNavigationView
        android:id="@+id/bottomnavigation"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_weight="0.5"
        android:background="#FFF"
        app:itemIconTint="#FF8200"
        app:itemTextColor="#FF8200"
        app:menu="@menu/navigation_action"></com.google.android.material.bottomnavigation.BottomNavigationView>

</LinearLayout>
```

### 4. FrameLayout에 각각 화면이 될 xml파일과 xml파일을 연결해주는 Fragment.kt를 선언합니다.

![xml파일들](https://user-images.githubusercontent.com/68115246/118349262-9d0e3380-b58a-11eb-8a08-3c71ffa0e5bf.png)

저는 xml파일을 이렇게 3개를 생성을 했고

![fragment1](https://user-images.githubusercontent.com/68115246/118349276-bca55c00-b58a-11eb-8d1e-4482b35f462a.png)
framebottomnav1에 연결하는 fragment를 생성후 onCreateView 메서드에서 fragment_bottomnav1을 연결했습니다.

![fragment2](https://user-images.githubusercontent.com/68115246/118349282-c62ec400-b58a-11eb-870b-186a2cb95afc.png)
framebottomnav2에 연결하는 fragment를 생성후 onCreateView 메서드에서 fragment_bottomnav2을 연결했습니다.

![fragment3](https://user-images.githubusercontent.com/68115246/118349288-cf1f9580-b58a-11eb-82a9-131969161895.png)
framebottomnav3에 연결하는 fragment를 생성후 onCreateView 메서드에서 fragment_bottomnav3을 연결했습니다.

### 5. BottomNavigation을 설정하는 Main.kt를 만듭니다.

```
// BottomnavMain중 일부입니다.
class BottomnavMain : AppCompatActivity(), BottomNavigationView.OnNavigationItemSelectedListener{
```
BottomNavigationView.OnNavigationItemSelectedListener인터페이스를 implement한 후

onNavigationItemSelected를 오버라이딩해서 다음과 같이 코드를 작성합니다.
```
override fun onNavigationItemSelected(item: MenuItem): Boolean {
when(item.itemId){
    R.id.store ->{//BottomnavFragment1을 호출한다
        storeFragment = BottomnavFragment1.newInstance()
        supportFragmentManager.beginTransaction().replace(R.id.bottomnav_framelayout, storeFragment).commit()
    }
    R.id.now_search -> {//BottomnavFragment2을 호출한다
        now_searchFragment = BottomnavFragment2.newInstance()
        val transaction = supportFragmentManager.beginTransaction()
        transaction.replace(R.id.bottomnav_framelayout, bnf2)
        transaction.commit()
    }
    R.id.setting_search -> {//BottomnavFragment3을 호출한다
        setting_searchFragment = BottomnavFragment3.newInstance()
        val transaction = supportFragmentManager.beginTransaction()
        transaction.replace(R.id.bottomnav_framelayout, bnf3)
        transaction.commit()
    }

}
```

이 코드를 보충설명을 하자면 유저가 선택한 네비게이션 바의 내용을 item(MenuItem 클래스의 변수)을 토대로 어떠한 화면을 띄우는지 명령하는 코드입니다.

또한 화면을 보여주기 위해 프래그먼트를 .newInstance해 프래그먼트를 가져오고, supportFragmentManager를 가져와 beginTransaction()으로 화면을 받아들일 준비를 합니다. .replace로 어떠한 화면을 보여줄지 설정후, .commit()을 통해 완성시킵니다.