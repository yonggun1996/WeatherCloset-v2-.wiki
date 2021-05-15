## 이번에는 프래그먼트에서 데이터를 전달하는 방법에 대해 작성하겠습니다.

### - 개요
BottomnavMain에서 사용자에게 위치권한을 허가받은 후 위도와 경도를 넘겨야 하는데 기존 Activity에서 실행했다면 Intent로 전달했겠지만 Fragment는 어떠한 방법으로 전달할지 몰라 이번에도 구글링으로 답을 찾아냈습니다.

### Bundle() : Fragment에서 Activity 혹은 Fragment에서 Fragment로 데이터를 전달하기 위해 사용됩니다.

저는 네비게이션 바에서 항목을 클릭했을때 각각의 프래그먼트로 위도와 경도를 전달을 하게끔 코드를 짰습니다.

```
override fun onNavigationItemSelected(item: MenuItem): Boolean {
    when(item.itemId){
        R.id.store ->{
            storeFragment = BottomnavFragment1.newInstance()
            supportFragmentManager.beginTransaction().replace(R.id.bottomnav_framelayout, storeFragment).commit()
        }
        R.id.now_search -> {
            now_searchFragment = BottomnavFragment2.newInstance()

            var bundle = Bundle()//프래그먼트는 Bundle로 데이터를 주고 받아야 해서 Bundle 객체 선언
            bundle.putDouble("latitude",latitude)//bundle로 데이터를 저장하는 방법, "latitude"는 키가 되고 기존에 구했던 위도를 저장한다 마찬가질 아래는 경도를 저정한다
            bundle.putDouble("longitude",longitude)

            bnf2.arguments = bundle

            val transaction = supportFragmentManager.beginTransaction()
            transaction.replace(R.id.bottomnav_framelayout, bnf2)
            transaction.commit()
        }
        R.id.setting_search -> {
            if(now_item == 4){
                viewConfilmWeather(fragment3_date_time_List)
            }else{
                setting_searchFragment = BottomnavFragment3.newInstance()

                var bnf3 = BottomnavFragment3()//BottomnavFragment2 프래그먼트로 넘기기 위해 변수 선언
                var bundle = Bundle()//프래그먼트는 Bundle로 데이터를 주고 받아야 해서 Bundle 객체 선언
                bundle.putDouble("latitude",latitude)//bundle로 데이터를 저장하는 방법, "latitude"는 키가 되고 기존에 구했던 위도를 저장한다 마찬가질 아래는 경도를 저정한다
                bundle.putDouble("longitude",longitude)

                bnf3.arguments = bundle

                val transaction = supportFragmentManager.beginTransaction()
                transaction.replace(R.id.bottomnav_framelayout, bnf3)
                transaction.commit()
            }

        }

    }
}
```

R.id.now_search 와 R.id.setting_search를 보게되면 bundle을 이용해 데이터를 넘기는 것을 확인할 수 있습니다. 방법은 다음과 같습니다.

1. 특정 프래그먼트로 넘기기 위한 프래그먼트 변수를 선언합니다.
ex) BottomnavFragment3로 위도와 경도를 넘겨야 할 경우

```var bnf3 = BottomnavFragment3()//BottomnavFragment2 프래그먼트로 넘기기 위해 변수 선언
```

2. 데이터를 주고 받기 위해 Bundle 객체 선언
```var bundle = Bundle()//프래그먼트는 Bundle로 데이터를 주고 받아야 해서 Bundle 객체 선언
```

3. 번들 변수에 데이터를 담는다
```bundle.putDouble("latitude",latitude)//bundle로 데이터를 저장하는 방법, "latitude"는 키가 되고 기존에 구했던 위도를 저장한다 마찬가지로 아래는 경도를 저정한다
   bundle.putDouble("longitude",longitude)
```

4. 보낸 데이터를 받는 OnCreate 메서드에 번들 변수를 넘깁니다.
```
bnf3.arguments = bundle
```

5. BottomnavFragment3에서 받은 변수를 꺼내어 static 변수에 저장합니다.
```
override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        arguments?.let {
            param1 = it.getString(ARG_PARAM1)
            param2 = it.getString(ARG_PARAM2)

            var latitude = it.getDouble("latitude")
            var longitude = it.getDouble("longitude")
            Log.d("Bottomnav2","받아온 결과 -> 위도 : ${latitude} / 경도 : ${longitude}")

            this.latitude = latitude
            this.longitude = longitude
        }
    }
```