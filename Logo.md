# 🏷️ Logo
###  📗 로고
- 애플리케이션을 실행 시 동적 로고 이미지를 가져와 더욱 인상 깊게 하여 사용자 경험을 개선
- 애플리케이션의 어떠한 부분이라도 터치 시 로그인 페이지로 이동

### 📘 Code
<details>
<summary>MainActivity</summary>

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

### 📕 Image
<details>
<summary>제작 이미지</summary> 
<p align="center">
  <img src="https://github.com/Puest/Pleme/assets/127130407/f94efd50-c06d-4531-9bbe-96feba94a8c4">
</p>
</details>