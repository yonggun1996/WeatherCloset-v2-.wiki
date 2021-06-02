## 개요 : 기존 1버전에서는 volley를 사용해 json데이터를 끌어들였습니다. volley 말고 다른 방법도 찾아봤는데 OKHTTP가 있었습니다. 

## 초반에는 Retrofit을 이용해보려 했으나 처음 봤을 때 접근하기 어려운 점도 있었고, Retrofit이 OKHTTP를 기반으로 사용하는 라이브러리라는 점에서 OKHTTP를 선택하게 됐습니다. 

## 또한 동기, 비동기 방식을 선택을 할 수 있다는 특징이 있다는 점도 알게 되었습니다.

※ 참고로 이 영상을 시청한 후 OKHTTP를 사용하게 되었습니다.

링크 : https://www.youtube.com/watch?v=_j36_ZwNf2Y&t=449s

1. okhttp 홈페이지에 들어가 종속성을 추가합니다.

```
implementation("com.squareup.okhttp3:okhttp:4.9.0")
```

2. GSON을 이용해서 데이터를 읽어들입니다. 참고로 GSON은 json 데이터를 java의 객체로 역직렬화, 직렬화 해주는 라이브러리 입니다. GSON 종속성도 추가해 줍니다.

```
implementation 'com.google.code.gson:gson:2.8.6'
```

3. BottomMain에서 json 데이터를 읽어들이는 코드를 작성합니다.

```kotlin
var weather_url = "https://api.openweathermap.org/data/2.5/onecall?lat=${latitude}&lon=${longitude}&exclude=24,daily=2&appid=APPKEY&units=metric"
val client = OkHttpClient()
val request = Request.Builder().url(weather_url).build()

  client.newCall(request).enqueue(object  : Callback{//enqueue 방식은 비동기 방식입니다. 저는 데이터를 가져오는 동안 프로그래스바를 활성화 해야해서 비동기로 했습니다.
      override fun onFailure(call: Call, e: IOException) {
          //parsing 하는데 실패했을 때
      }

      override fun onResponse(call: Call, response: Response) {
          //성공했을 경우
      }
  })
}
```

4. json 데이터를 끌어들어오는 클래스를 만듭니다. 저는 json 데이터 중 current object의 기온(temp), 체감온도(feels_like), weather 배열을 받을 예정이고, hourly의 시간(dt), 기온(temp), weather배열을 답을 예정입니다.

```kotlin
data class WeatherParse(var current : Current ?= null, var hourly : Array<Hourly>) {
    data class Current(var temp : Double, var feels_like : Double, var weather : Array<Weather>){
        data class Weather(var id : Int, var main : String, var description : String, var icon : String){

        }
    }

    data class Hourly(var dt : Long ?= null, var temp : Double ?= null, var weather : Array<Weather>){
        data class Weather(var id : Int, var main : String, var description : String, var icon : String){

        }
    }
}
```

이 코드는 자바로 따지면 getter와 setter라고 생각하면 됩니다. main에서 여러 데이터를 끌어오도록 코드를 작성했습니다. 그리고 jsonArray를 어떻게 해야할지 고민하다가 위와 같은 코드로 Array를 선언해 main에서도 array를 끌어왔습니다.

https://stackoverflow.com/questions/58170753/kotlin-com-google-gson-jsonsyntaxexception-java-lang-illegalstateexception-exp
여기서 Array로 끌어온다는걸 알고 시도해 봤습니다.

5. main에서 데이터를 끌어들입니다. 그리고 자바에서 getter를 사용하듯이 데이터를 가져옵니다.
```kotlin
override fun onResponse(call: Call, response: Response) {
    parseData_String = response?.body?.string()!!
    println("데이터 얻어온 결과 : ${parseData_String}")
    getjson = true

    var weatherParse = Gson().fromJson(parseData_String,WeatherParse::class.java)
    now_temp = weatherParse.current!!.temp//Current 클래스의 temp 변수를 읽어들인다
    now_feellike = weatherParse.current!!.feels_like//Current 클래스의 feels_like 변수를 읽어들인다
    //now_imageCode = weatherParse.current!!.weather[3].toString() -> 잘못된 방식

    var now_weather_Array = weatherParse.current!!.weather//current 파라미터에서 리스트로 선언된 Weather 배열을 읽어들인다
    now_imageCode = now_weather_Array[0].icon//그 리스트의 icon을 읽어들인다
    println("이미지 코드 : ${now_imageCode}")

    hourly_array = weatherParse.hourly//hourly 객체에 weather array를 가져온다
    println("0번 인덱스 시간 : ${hourly_array[0].dt}")
    println("0번 인덱스 온도 : ${hourly_array[0].temp}")

    hourly_weather_array = hourly_array[0].weather
    println("0번 인덱스 날씨 아이콘 : ${hourly_weather_array[0].icon}")
}

이러한 방법으로 OKHTTP를 사용했습니다.