# 🏷️ Logo
###  📗 로고
- 애플리케이션을 실행 시 동적 로고 이미지를 가져와 더욱 인상 깊게 하여 사용자 경험을 개선
- 애플리케이션의 어떠한 부분이라도 터치 시 로그인 페이지로 이동

### 📘 Code
<details>
<summary>MainActivity.kt</summary>

```
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        //손가락GIF 실행
        showGood();
    }

    //화면 전환
    override fun onTouchEvent(event: MotionEvent?): Boolean {
        val intent = Intent(this, MainActivity2::class.java)
        when (event?.action) {
            MotionEvent.ACTION_DOWN -> {
                startActivity(intent)
            }
        }
        overridePendingTransition(R.anim.vertical_enter, R.anim.non)
        return super.onTouchEvent(event)
    }

    override fun onBackPressed() {
        super.onBackPressed()
        overridePendingTransition(R.anim.non, R.anim.vertical_back)
    }

    //손가락 GIF 메서드
    fun showGood() {
        val imageView: ImageView = findViewById(R.id.imageView1)
        Glide.with(this).load(R.drawable.good).into(imageView)
    }
}
```
</details>

<details>
<summary>activity_main.xml</summary>

```
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@drawable/wallpaper"
    tools:context=".MainActivity">
    <ImageView
        android:id="@+id/imageView1"
        android:layout_width="180dp"
        android:layout_height="180dp"
        android:layout_marginStart="45dp"
        android:layout_marginTop="240dp"
        android:rotationX="180"
        android:src="@drawable/good"
        app:layout_constraintBottom_toTopOf="@+id/Main_title2"
        app:layout_constraintEnd_toStartOf="@+id/Main_title"
        app:layout_constraintHorizontal_bias="0.316"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintVertical_bias="0.602" />

    <ImageView
        android:id="@+id/Main_title"
        android:layout_width="161dp"
        android:layout_height="72dp"
        android:layout_marginEnd="85dp"
        android:layout_marginBottom="44dp"
        android:src="@drawable/leme"
        android:textColor="#FEFEFE"
        android:textSize="60sp"
        app:layout_constraintBottom_toBottomOf="@+id/Main_title2"
        app:layout_constraintEnd_toEndOf="parent" />

    <TextView
        android:id="@+id/Main_title2"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="67dp"
        android:layout_marginEnd="67dp"
        android:fontFamily="@font/bemin_1ttf"
        android:text="터치시 다음으로 넘어갑니다"
        android:textColor="#D8DFE5"
        android:textSize="24sp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />
</androidx.constraintlayout.widget.ConstraintLayout>
```
</details>

### 📕 Image
<details>
<summary>제작 이미지</summary> 
<p align="center">
  <img src="https://github.com/Puest/Pleme/assets/127130407/f94efd50-c06d-4531-9bbe-96feba94a8c4">
</p>
</details>